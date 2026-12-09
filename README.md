# Orange Dots: community app store for umbrelOS

An [Umbrel community app store](https://github.com/getumbrel/umbrel-community-app-store) that installs **[Orange Dots](https://github.com/JorgeBTCX21/orange-dots)**: every bitcoin entry on the price chart, with your cost basis. Watch-only, multisig supported.

## Install

1. On your Umbrel, install the **Mempool** app (Orange Dots reads your transactions and prices from it).
2. Open *App Store → ⋯ → Community App Stores*.
3. Paste `https://github.com/JorgeBTCX21/orange-dots-umbrel-app-store` and click *Add*.
4. Open the **JORGE BTC** store and install **Orange Dots**.

## Privacy on Umbrel

- The app runs in node-only mode (`SOURCES=node`). Mainnet addresses and prices go only to the Mempool app on the same device; the public mempool.space source is disabled on the server.
- The xpub or descriptor never leaves your browser.
- Practice networks (Testnet4, Signet) use public mempool.space, since your node has no test networks. Those coins are worthless. To turn them off, set `TESTNETS: "false"` in `jorgebtc-orange-dots/docker-compose.yml`.

Details: [PRIVACY.md](https://github.com/JorgeBTCX21/orange-dots/blob/main/PRIVACY.md).

## Maintainer checklist for a new version

1. In the main repository, push a tag such as `v0.1.1`. The **Docker image** workflow builds the image for amd64 and arm64 and publishes it to `ghcr.io/jorgebtcx21/orange-dots`.
2. The first time only: in GitHub, *Packages → orange-dots → Package settings*, set the visibility to **Public**.
3. Copy the digest from the workflow summary into `jorgebtc-orange-dots/docker-compose.yml` (in place of `REPLACE_WITH_DIGEST`), and update `version` and `releaseNotes` in `umbrel-app.yml`.
4. Commit and push this repository. Umbrel shows the update.

The official Umbrel App Store is not accepting submissions at the moment (see the [umbrel-apps README](https://github.com/getumbrel/umbrel-apps)). A community store is the supported way to distribute the app until then.

## License

MIT
