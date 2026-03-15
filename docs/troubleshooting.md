# Troubleshooting PrismAI on macOS

## PrismAI says it was not reachable

PrismAI starts a local backend on `127.0.0.1` and now prefers port `3033`, with fallbacks to `3032` and `3031`.

If PrismAI does not load fully:

1. Quit PrismAI completely.
2. Re-open it from `Applications`.
3. Make sure you are not launching it from the mounted DMG.
4. If the loader exposes a logs button, open the logs folder and inspect the latest startup logs.

## macOS says the app cannot be opened

If this is a preview build and notarization is not yet complete:

1. Open `Applications`.
2. Right-click `PrismAI.app`.
3. Choose `Open`.
4. Confirm the second `Open` prompt.

## PrismAI starts but pauses in the loader

The current desktop build has a hardened startup path and should show more useful startup details than a generic spinner. If it still pauses:

- restart PrismAI from `Applications`
- avoid running it from the DMG mount
- review the app logs from the loader if available

## I want the latest build

The canonical preview download is always the latest DMG attached to the GitHub release page:

- [PrismAI release page](https://github.com/jedisherpa/Prism-App-VIP-Try-Me/releases/tag/v0.1.0)
