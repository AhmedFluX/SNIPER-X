# 𝐒𝐍𝐈𝐏𝐄𝐑-𝐗

SNIPER-X is a rebranded deployment package built from the Levanter source archive supplied for this project. The original `lib/`, `plugins/`, language packs, media, and database modules are retained.

**Footer:** `© 𝐏oᴡᴇʀᴇᴅ 𝐁ʏ 𝐀нᴍᴇᴅ`

## Deploy on Heroku

1. Upload this repository to a **public GitHub repository** named `AhmedFluX/SNIPER-X` (or update the repository URL in `app.json`).
2. Open the Heroku deploy button URL below after the repository is public:

   `https://www.heroku.com/deploy?template=https://github.com/AhmedFluX/SNIPER-X`

3. Set `SESSION_ID` to your own WhatsApp session string in Heroku's private config form. Never paste it into GitHub, a public issue, a website URL, or chat.
4. Complete deployment. The `worker` process runs `node index.js`.

The Heroku Button requires a valid root `app.json` and a GitHub-hosted repository. See the official [Heroku Button guide](https://devcenter.heroku.com/articles/heroku-button).

## Important audit notes

- The supplied archive has heavily obfuscated runtime files (including core client/auth modules). Those files are preserved unchanged; this package does **not** claim that their internals have been security-audited. Review them before deploying to a WhatsApp account.
- The supplied archive does not include a standalone pairing website or a documented pairing-code API. Therefore this package does **not** pretend that a Vercel pairing page is already functional. `SESSION_ID` must come from a pairing flow you trust.
- A reliable pairing flow needs a persistent WhatsApp socket and private session storage. Vercel Functions are request-driven and have execution limits; use Vercel for the web UI only if the actual pairing backend is hosted separately on a persistent service. See [Vercel Functions documentation](https://vercel.com/docs/functions).
- No Heroku API key is required by this bot's basic deployment. Do not add your personal Heroku API key to this repository.
- The channel-follow feature is not silently enabled or added because the supplied source does not expose a verified implementation for it.

## Runtime

- Node.js 22 container image
- FFmpeg installed in the image
- Heroku `worker` process
- SQLite is the source default when `DATABASE_URL` is not configured. Review persistence requirements before relying on local database state on an ephemeral container platform.

## Environment variables

| Variable | Default | Purpose |
|---|---:|---|
| `SESSION_ID` | — | Required private WhatsApp session |
| `PREFIX` | `.` | Command prefix |
| `SUDO` | empty | Optional admin numbers |
| `BOT_LANG` | `en` | Bot language |
| `ALWAYS_ONLINE` | `false` | Online presence setting |
| `AUTO_STATUS_VIEW` | `false` | Status viewing setting |
| `SEND_READ` | `false` | Read receipts setting |
| `WARN_LIMIT` | `3` | Warning limit |
| `DISABLE_START_MESSAGE` | `false` | Startup message toggle |

## Credits and source

This package preserves the upstream project structure and dependencies from the user-provided Levanter archive. Retain and review the original project license and attribution before publishing a fork.
