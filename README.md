<div align="center">

# POLIS

### Community Ticket System for Decentralized Platforms

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Open Source](https://img.shields.io/badge/Open%20Source-%E2%9D%A4-red)](https://github.com/NeaBouli/polis)

**© 2026 Vendetta Labs — MIT License**

</div>

---

## What is POLIS?

POLIS is a **zero-infrastructure community ticket system** that uses GitHub Issues as its backend. It requires no server, no database, and no hosting costs beyond GitHub Pages.

- **Storage**: GitHub Issues API — each ticket is a GitHub Issue
- **Votes**: GitHub Reactions (+1) — API-enforced 1 vote per user
- **Identity**: GitHub OAuth 2.0 — email-verified, spam-resistant
- **Moderation**: Community-driven — 3 votes promote, 3 flags suppress
- **Cost**: Zero — GitHub Pages + Cloudflare Worker free tier

## Architecture

```
┌─────────────────────────────────┐
│   Static Frontend (GitHub Pages) │
│   tickets/index.html             │
│   tickets/config.js              │
│   tickets/polis.js               │
│   tickets/style.css              │
└────────────┬────────────────────┘
             │ REST API
             ▼
┌─────────────────────────────────┐
│   GitHub Issues API              │
│   Reactions API                  │
│   (NeaBouli/pnyx-community)     │
└─────────────────────────────────┘
             │ OAuth token exchange only
             ▼
┌─────────────────────────────────┐
│   Cloudflare Worker (free tier)  │
│   oauth-proxy.js                 │
│   (exchanges code → token)       │
└─────────────────────────────────┘
```

## Three-Tier Anti-Spam Architecture

| Tier | Mechanism | Phase |
|---|---|---|
| **Tier 1** | GitHub OAuth + Account Age Filter + Community Quorum | ✅ Phase 1 (current) |
| **Tier 2** | Browser-native Proof-of-Work (SHA-256 Hashcash) | 🔜 Phase 2 (stub ready) |
| **Tier 3** | Ed25519 Nullifier Identity (ekklesia MOD-01) | 🔜 Phase 3 (stub ready) |

## Quick Start

### 1. Fork or Copy

Copy the `tickets/` folder to your GitHub Pages site.

### 2. Create Community Repo

```bash
gh repo create YourOrg/community --public
```

### 3. Create Labels

```bash
gh label create "status:pending"    --color "f59e0b" --repo YourOrg/community
gh label create "status:open"       --color "22c55e" --repo YourOrg/community
gh label create "status:claimed"    --color "3b82f6" --repo YourOrg/community
gh label create "status:resolved"   --color "8b5cf6" --repo YourOrg/community
gh label create "category:bug"      --color "ef4444" --repo YourOrg/community
gh label create "category:feature"  --color "3b82f6" --repo YourOrg/community
gh label create "category:docs"     --color "8b5cf6" --repo YourOrg/community
gh label create "category:infra"    --color "f59e0b" --repo YourOrg/community
gh label create "category:ux"       --color "ec4899" --repo YourOrg/community
gh label create "category:security" --color "dc2626" --repo YourOrg/community
```

### 4. GitHub OAuth App

1. Go to github.com/settings/developers → OAuth Apps → New
2. Callback URL: `https://yoursite.github.io/tickets/auth/callback.html`
3. Save Client ID and Client Secret

### 5. Deploy Cloudflare Worker

```bash
cd cloudflare-worker
npm install -g wrangler
wrangler login
wrangler secret put GITHUB_CLIENT_ID
wrangler secret put GITHUB_CLIENT_SECRET
wrangler deploy
```

### 6. Update Config

Edit `tickets/config.js`:
```javascript
repo: "YourOrg/community",
oauth: {
  clientId: "YOUR_CLIENT_ID",
  workerUrl: "https://your-worker.workers.dev",
}
```

### 7. Push

```bash
git add . && git commit -m "feat: POLIS ticket system" && git push
```

## File Structure

```
polis/
├── tickets/
│   ├── index.html          — Full POLIS board UI
│   ├── config.js           — Centralized configuration
│   ├── polis.js            — Application logic
│   ├── style.css           — Styles
│   ├── setup.md            — Detailed setup guide
│   └── auth/
│       └── callback.html   — OAuth callback handler
├── cloudflare-worker/
│   ├── oauth-proxy.js      — Token exchange (only server component)
│   └── wrangler.toml       — Worker deployment config
├── docs/
│   └── POLIS-RFC-001.pdf   — Technical whitepaper
├── LICENSE                  — MIT
└── README.md               — This file
```

## Security Model

- **No client_secret in frontend** — secret lives only in Cloudflare Worker
- **Token in sessionStorage** — cleared on tab close, never in localStorage
- **CSRF protection** — state parameter validated on OAuth callback
- **Account age filter** — accounts <30 days → pending queue
- **Community quorum** — 3 votes to promote, 3 flags to suppress
- **XSS prevention** — delegated to GitHub's markdown sanitizer

## Related Projects

- [ekklesia.gr](https://github.com/NeaBouli/pnyx) — Digital Direct Democracy Platform
- [TrueRepublic](https://github.com/NeaBouli/TrueRepublic) — Cosmos SDK Blockchain

## Whitepaper

See `docs/POLIS-RFC-001.pdf` for the full technical specification covering:
- Threat model and attacker taxonomy
- Tier 1: GitHub as Backend (current implementation)
- Tier 2: Proof-of-Work Captcha (browser-native SHA-256)
- Tier 3: Nullifier Identity Integration (Ed25519, ekklesia MOD-01)
- Decision matrix and phased rollout recommendation

## License

MIT License — Copyright (c) 2026 Vendetta Labs

Free to use, modify, and distribute.
