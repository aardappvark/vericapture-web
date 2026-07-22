# vericapture-web

Public web presence for the **VeriCapture** Solana Seeker dApp, served by GitHub Pages
from `main:/docs`.

**Live:** https://aardappvark.github.io/vericapture-web/

## Why this exists

The app previously referenced a `vericapture.app` domain that was never registered and
does not resolve. That domain was load-bearing in three places, all of which now point
here instead:

| Use | Where |
|-----|-------|
| Mobile Wallet Adapter `identityUri` (what the wallet shows as the app's identity) | `WalletViewModel.kt` |
| Sign-In-With-Solana `domain` field | `WalletViewModel.kt` |
| `https` deep-link host for `/verify` | `AndroidManifest.xml` |

## Pages

- `docs/index.html` — landing / app identity page.
- `docs/verify.html` — deep-link target. Reads `?hash=<64-hex>` and offers an
  `vericapture://verify?hash=…` hand-off into the app, plus a Solana Explorer search.

## Note on Android App Links

The `https` intent filter is **not** `autoVerify`. Automatic App Link verification needs
`/.well-known/assetlinks.json` at the **domain root**, which a GitHub Pages *project*
site (`aardappvark.github.io/vericapture-web/`) cannot serve — it would have to live in
the user site repo (`aardappvark.github.io`). Without autoVerify the link still opens the
app via the system chooser, and the `vericapture://` custom scheme works unconditionally.

To enable true App Links later: register a real domain (or use the user Pages site), serve
`assetlinks.json` with the release signing cert SHA-256, and restore `android:autoVerify="true"`.

## Legal

Legal documents live in a separate repo: https://aardappvark.github.io/vericapture-legal/

© 2026 MidMightBit Games. Melbourne, VIC, Australia.
