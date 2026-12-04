# Justwrite

**A calm, private space to write.** Justwrite is a local-first notes app for focused writing, quick drafts, and everyday ideas. Open it in your browser and start writing—no account required.

[![Visit Justwrite](https://img.shields.io/badge/Visit-justwrite.sbs-2563eb?style=flat-square)](https://justwrite.sbs) [![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

![Justwrite writing workspace on desktop](public/screenshots/justwrite-desktop-install.png)

## Why Justwrite

- **Write without signing in.** Notes are saved in your browser as you type.
- **Keep writing offline.** The installable web app caches its shell for supported browsers after the first visit.
- **Stay focused.** Use Focus Mode, Markdown preview, themes, adjustable typography, ambient scenes, and optional typing sounds.
- **Move between devices.** Pair devices with *Your Book* sync; note data is encrypted in your browser before it is sent to the sync service.
- **Share a note when you choose.** Create a link for an encrypted note. The decryption key stays in the URL fragment, which browsers do not send to the server.
- **Take your writing with you.** Export notes as plain text, Markdown, or JSON.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Alt` + `1` | Create a note |
| `Alt` + `2` | Toggle light or dark theme |
| `Alt` + `3` | Toggle Focus Mode |
| `Alt` + `4` | Increase font size |
| `Alt` + `5` | Toggle typing sounds |
| `Alt` + `6` | Toggle notebook lines |
| `Alt` + `7` | Toggle Ambient Mode |
| `Alt` + `8` | Toggle Markdown preview |
| `Ctrl/Cmd` + `B` | Bold |
| `Ctrl/Cmd` + `I` | Italic |
| `Ctrl/Cmd` + `K` | Insert a link |

On macOS, use `Option` for `Alt` and `Cmd` for `Ctrl`.

## Run locally

### Requirements

- Node.js 20 or later
- npm (included with Node.js)

### Start the development server

```bash
git clone https://github.com/HeaLthyDrugs/justwrite.git
cd justwrite
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Notes and settings are stored in the browser you use.

### Docker

```bash
docker compose up --build
```

Then open [http://localhost:3000](http://localhost:3000).

## Build and deploy

Create and run a production build locally:

```bash
npm run build
npm start
```

Justwrite is configured for [Cloudflare Workers](https://developers.cloudflare.com/workers/) through OpenNext. To deploy, install the project dependencies, authenticate Wrangler with your Cloudflare account, and run:

```bash
npm run deploy
```

The production sync and share APIs use the `JUSTWRITE_SYNC_KV` namespace configured in `wrangler.jsonc`. Configure that binding in your Cloudflare account before deploying. The in-memory fallback is for local development and does not persist across restarts.

Other useful commands:

```bash
npm run lint       # Check the code with ESLint
npm run preview    # Build and preview the Cloudflare Worker locally
```

## Project stack

- [Next.js](https://nextjs.org/) and React
- TypeScript
- Tailwind CSS
- OpenNext for Cloudflare Workers
- Cloudflare KV for encrypted sync and shared-note payloads

## Privacy and data

Notes are saved locally in browser storage by default. If you enable sync or create a share link, encrypted note data is sent to the app's service so it can be retrieved on another device or through the link. Keep your sync code and share links private. See the [Privacy Policy](https://justwrite.sbs/privacy-policy), [Terms of Service](https://justwrite.sbs/terms-of-service), and [How sync and sharing work](https://justwrite.sbs/how-it-works) for details.

## Contributing

Bug reports, ideas, and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security reports, see [SECURITY.md](SECURITY.md).

## License

The source code in this repository is released under the [MIT License](LICENSE), except where a file or directory states otherwise. Third-party audio, video, and other media may have separate terms; see [ASSETS_LICENSE.md](ASSETS_LICENSE.md).
