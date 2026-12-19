# xtool GrandSlam login fix

Fix for `xtool auth login` (password mode) failing with HTTP 503 from
Apple GrandSlam and HTTP 502 from the default Mac anisette server.
Verified end-to-end with a real Apple ID login + 2FA on 2026-12-19.

## What it does

1. Retries transient HTTP 502/503/504 with backoff, fresh anisette
   data per attempt, printing each retry.
2. Falls back across Mac anisette servers:
   `mac-ani.jkcoxson.com` → `new.ani.sidestore.io` →
   `ani3.stikstore.app`. `XTL_ANISETTE_URL` pins one server.
3. Sanitizes client-info spellings Apple's edge drops
   (`<macOS;` → `<Mac OS X;`, `com.apple.dt.Xcode` → `com.apple.akd/1.0`).
4. Sends `Content-Type: text/xml` for GrandSlam requests.

## Apply

Based on xtool 1.25.1:

```bash
git clone https://github.com/xtool-org/xtool
cd xtool
git checkout 1.25.1
git apply /path/to/xtool-gsa-fix.patch
swift build -c release --product xtool
```

Changed files are also included under `Sources/` for reference.
`PULL_REQUEST.md` contains the upstream PR text.
