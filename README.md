# UPSCMON Developer Console

Separate PWA derived from the actual UPSCMON v2.6 LiveSync archive. The original archive is unchanged. The single HTML contains the original developer markup and its supporting app runtime (including hidden student DOM dependencies); it is not a minimal clean-room extraction. PWA installation additionally requires the manifest, worker and icons.

## Deploy
1. Create a NEW GitHub repository, e.g. `UPSCMON-Developer`. Prefer a separate HTTPS origin if available; do not deploy into the original app's folder or replace any of its files.
2. Upload all files in this package to the new repository root. Enable GitHub Pages from that branch/root.
3. Open the new URL in Chrome/Edge. Enter the exact published main UPSCMON URL on the first-run screen. The original app derives its cloud feed scope and realtime channel hash from its repository path; the console reproduces that scope while using separate local storage and IndexedDB names.
4. The console attempts to recover the existing Developer Vault. Sign in with the existing credentials and email OTP. If the vault is not available, retry; do not create a replacement vault. If the main app uses a locally overridden Apps Script URL rather than the embedded default, the console will need that same configuration (contact the maintainer if it cannot hydrate before login).
5. Set the existing backend admin token in the existing Developer panel when required. For live commands, enter a server-issued live session token in the added field. Do not commit tokens or passwords to GitHub.
6. Install using Chrome/Edge's Install app menu once the dashboard is loaded. The new manifest has its own ID, name, icons and service worker cache prefix.

## Compatibility and limits
- Original developer markup and controls retained, except student preview buttons and close-to-student navigation hidden. Existing app runtime retained for dependencies.
- Existing Apps Script default endpoint, cloud payloads and storage paths retained. Actual deployed endpoint and permissions not verified. The main URL determines the existing scope; it does not discover private local configuration.
- Existing developer authentication is client-side in part; server must independently authorize every privileged read/write. Existing cloud vault recovery and OTP implementation must be audited before public deployment. Do not expose a privileged console to untrusted users without server-side authentication. No new credentials are bundled.
- Existing backend must implement live_publish/live_checkin/live_ack and issue/validate session tokens; main user apps must run compatible v2.6 clients. Polling is not guaranteed instantaneous. Existing developer session IDs are canonical, so separate developer logins may replace or revoke each other; regular aspirant sessions are not intentionally changed.
- Arbitrary HTML/CSS/JS patch execution and publication disabled in this console. Use predefined refresh/sync/check-update commands or deploy a reviewed hosted user build. Existing OTA publisher publishes metadata, not a new hosted HTML build.
- Do not use storage restore/backup or destructive admin controls without checking their scope; existing shared cloud actions intentionally affect the main app's shared records.
- Syntax checks only; no live backend, browser installation, OTP, or Android delivery tests performed.
