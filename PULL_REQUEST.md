# xtool Pull Request draft

## Title
gsa: retry transient 502/503/504, fall back across Mac anisette servers, sanitize client-info

## Body

Password login (`xtool auth login`, mode 1) was failing with HTTP 503
from `gsa.apple.com/grandslam/GsService2` (see #523), and the default
Mac anisette server (`mac-ani.jkcoxson.com`) was returning HTTP 502,
which made login impossible even though other Mac anisette servers
were up.

This change, verified end-to-end with a real Apple ID login + 2FA on
2026-12-19 (WSL2 Ubuntu, xtool based on 1.25.1):

1. **Retry transient errors** (`GrandSlamRetry`): GrandSlam, lookup,
   provisioning and anisette requests retry HTTP 502/503/504 with
   backoff (3s, 6s, 9s, 12s, then 15s), fetching fresh anisette data
   per attempt. Each retry is printed so login no longer appears hung.
2. **Mac anisette server fallback**: `OmnisetteADIProvider` tries
   `mac-ani.jkcoxson.com`, then `new.ani.sidestore.io`, then
   `ani3.stikstore.app`, moving to the next server on failure and
   remembering the one that worked. `XTL_ANISETTE_URL` still pins a
   single server. Android anisette servers are deliberately not used:
   Apple refuses them with environment mismatch (-29003).
3. **Client-info sanitization**: rewrite `<macOS;` to `<Mac OS X;` and
   `com.apple.dt.Xcode` to `com.apple.akd/1.0` if an anisette server
   serves the spellings Apple's edge drops with 503.
4. **Content-Type**: send `text/xml` instead of `text/x-xml-plist`
   for GrandSlam and provisioning requests.
5. **Bound WebSocket upgrades**: cancel an anisette-server upgrade after
   30 seconds so the existing server fallback can proceed.
6. **Auth status errors**: use the throwing optional-token lookup so
   storage read failures are reported instead of appearing logged out.

Notes for reviewers:
- Retry counts are bounded (6 for GrandSlam operations, 3 per
  anisette server) to avoid hammering Apple.
- `XTL_CLIENT_INFO` / `XTL_USER_AGENT` overrides are included for
  diagnosis; happy to drop them if unwanted.

Fixes #523 (login succeeds; the underlying intermittent 503 from
Apple's edge is retried through).
