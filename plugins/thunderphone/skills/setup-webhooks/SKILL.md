---
name: setup-webhooks
description: Create, test, verify, rotate, or troubleshoot ThunderPhone webhook endpoints. Use when someone asks for call events, incoming or complete notifications, webhook signing secrets, X-ThunderPhone-Signature-V2 or X-ThunderPhone-Signature verification, HMAC code in Python or TypeScript, replay protection, retries, or duplicate delivery handling.
license: MIT
compatibility: Requires THUNDERPHONE_API_KEY and a public HTTPS receiver that can retain the raw request body.
metadata:
  author: thunderphone
  version: "1.0"
---

# Set up signed webhooks

1. **Choose events.** Subscribe only to required event families. Common choices
   include `telephony.incoming`, `telephony.complete`, tool and turn events,
   `web.*`, `voice.*`, `call.graded`, `issue.reported`, `test-call.completed`,
   and `alert.triggered`. Confirm exact values in the events reference.
2. **Create an HTTPS receiver.** Preserve the exact raw request bytes. Parse JSON
   only after signature verification. Return a fast success and queue slower
   work.
3. **Create the endpoint** with `POST /v1/developer/webhook-endpoints`. The
   create response is the only time the signing secret is returned, so never
   let it reach the terminal, a log, or chat: capture the response, write the
   secret straight to its store, and print only the endpoint ID.

```json request POST /v1/developer/webhook-endpoints
{
  "label": "Production call events",
  "url": "https://example.com/thunderphone/hook",
  "events": ["telephony.incoming", "telephony.complete"]
}
```

```bash
# The response holds the signing secret: keep it in an owner-only temp file,
# never on stdout, and remove the file whatever happens.
(
  set -euo pipefail
  umask 077
  response_file="$(mktemp)"
  trap 'rm -f "$response_file"' EXIT
  status="$(curl --silent --show-error -o "$response_file" -w '%{http_code}' \
    -X POST https://api.thunderphone.com/v1/developer/webhook-endpoints \
    -H "Authorization: Bearer $THUNDERPHONE_API_KEY" \
    -H "Content-Type: application/json" \
    -H "X-ThunderPhone-Client: skills/setup-webhooks@1.0" \
    --data-binary @webhook-endpoint.json)"
  if [ "$status" != 201 ]; then
    echo "Endpoint creation failed (HTTP $status):" >&2
    jq 'if type == "object" then del(.secret) else . end' "$response_file" >&2 \
      || echo "(response body was not JSON)" >&2
    exit 1
  fi
  rm -f thunderphone-webhook.env
  # Send the secret straight to its store. Replace this line with your secret
  # manager's "create from stdin" command; the default is an owner-only env file.
  jq -er '.secret' "$response_file" \
    | sed 's/^/THUNDERPHONE_WEBHOOK_SECRET=/' > thunderphone-webhook.env
  jq -er '"Created webhook endpoint \(.id)"' "$response_file"
)
```

   If you used the env file (created `0600`), load it into the receiver's
   secret store, then delete it. If the secret is lost or exposed, rotate it with
   `POST /v1/developer/webhook-endpoints/{endpoint_id}/rotate-secret` the same way.
4. **Verify every delivery** with `X-ThunderPhone-Signature-V2`
   (`t=<unix seconds>,v1=<hex>`): HMAC-SHA256 over
   `<t>\n<METHOD>\n<path and query>\n<raw body>`, compared in constant time,
   and reject a `t` more than 300 seconds from your clock so a captured request
   cannot be replayed. The legacy `X-ThunderPhone-Signature` signs the body only
   and never expires; do not rely on it for new receivers. The ThunderPhone SDKs
   ship this check as `verify_signature` / `verifySignature`.

```python
import hashlib, hmac, os, time

def verify_thunderphone(header: str, method: str, path: str, raw_body: bytes) -> bool:
    """path is the path plus ?query exactly as received; raw_body is unparsed."""
    timestamp, signatures = None, []
    for item in (header or "").split(","):
        key, _, value = item.strip().partition("=")
        if key == "t" and value.isdigit() and len(value) <= 15:
            timestamp = int(value)
        elif key == "v1":
            signatures.append(value)
    if timestamp is None or abs(time.time() - timestamp) > 300:
        return False
    signed = f"{timestamp}\n{method.upper()}\n{path}\n".encode() + raw_body
    expected = hmac.new(os.environ["THUNDERPHONE_WEBHOOK_SECRET"].encode(),
                        signed, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(expected, sig) for sig in signatures)
```

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

// path is the path plus ?query exactly as received (Express: req.originalUrl).
export function verifyThunderPhone(header: string | undefined, method: string,
                                   path: string, rawBody: Buffer): boolean {
  let timestamp: number | undefined;
  const signatures: string[] = [];
  for (const item of (header ?? "").split(",")) {
    const [key, value = ""] = item.trim().split(/=(.*)/s);
    if (key === "t" && /^\d{1,15}$/.test(value)) timestamp = Number(value);
    else if (key === "v1") signatures.push(value);
  }
  if (timestamp === undefined || Math.abs(Date.now() / 1000 - timestamp) > 300) return false;
  const wanted = Buffer.from(
    createHmac("sha256", process.env.THUNDERPHONE_WEBHOOK_SECRET!)
      .update(`${timestamp}\n${method.toUpperCase()}\n${path}\n`).update(rawBody).digest("hex"),
  );
  return signatures.some((sig) => {
    const received = Buffer.from(sig, "utf8");
    return received.length === wanted.length && timingSafeEqual(received, wanted);
  });
}
```

5. **Make processing idempotent.** Claim the `event_id` atomically *before*
   any side effect (a unique-key insert such as `INSERT ... ON CONFLICT DO
   NOTHING`, or Redis `SET key <random token> NX EX 300`); a copy that loses
   the claim answers `200` if the event is done, or `409` if it is still running
   so ThunderPhone retries later. Mark the claim done (keep it 2 days) on
   success and release it on failure, so a retry can run, but only while it
   still holds your token (compare and write in one Lua script), or a handler
   that outlived its lease clears a retry's claim. Checking "seen?" and
   recording the ID after the side effects lets two concurrent copies both run
   them. No lease is perfect, so key the side effects themselves on `event_id`
   (or the call ID) too.
6. **Test the endpoint** using
   `POST /v1/developer/webhook-endpoints/{endpoint_id}/test`, then trigger one
   real controlled event.
7. **Verify.** Confirm valid events pass, a changed byte or signature fails, the
   receiver returns quickly, and retrying the same event creates one effect.

## Errors

| Symptom | Cause | Fix |
|---|---|---|
| Every signature fails | JSON was parsed/reserialized before hashing, the path was decoded or rebuilt, or the wrong secret is loaded | Hash raw bytes and the path as received, and confirm the endpoint-specific secret. |
| Every request is rejected as too old | The receiver's clock is off by more than 5 minutes | Sync the clock (NTP); do not widen the window. |
| Valid request crashes timing-safe compare | Encodings or lengths differ | Decode consistently and reject unequal lengths before comparison. |
| Duplicate side effects | Delivery was treated as exactly-once | Persist a delivery key and make consumers idempotent. |
| Test passes but real events do not | Wrong event selection or environment endpoint | Read the endpoint record and trigger the exact subscribed event. |

## Source and safety rules

- Use [webhook endpoints](https://thunderphone.com/docs/webhooks/endpoints.md), [events](https://thunderphone.com/docs/webhooks/events.md), and [signature verification](https://thunderphone.com/docs/guides/verify-webhook-signatures.md).
- Never print or log the endpoint signing secret (including the create or rotate response that carries it), authorization header, or unredacted sensitive payload.
- Reject before parsing or acting when signature verification fails.
- A test delivery proves reachability, not every production event path.

See [references/webhook-checklist.md](references/webhook-checklist.md).
