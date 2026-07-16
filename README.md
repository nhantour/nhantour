# Nader Hantour

One operator + an AI brain, shipping from a home server.

I build and run a portfolio of live products solo — every one of these is
real, deployed, and checkable:

| Live | What |
|---|---|
| [showhatch.com](https://showhatch.com) | White-label ticketing storefronts for artists — self-provisions a full tenant in ~3 min after Stripe checkout, $0 platform fee |
| [kit.showhatch.com](https://kit.showhatch.com) | **HatchKit** — showhatch's multi-tenant engine, packaged as a paid kit |
| [sygnliq.com](https://sygnliq.com) | Forensic backtest audits — finds the impossible fills before you fund the strategy |
| [intelixsystems.com](https://intelixsystems.com) | Sovereign AI advisory — own your stack, own your data |
| [intelixlab.com](https://intelixlab.com) | The lab: everything I extract from production, MIT and free |
| [inferenceview.com](https://inferenceview.com) | See inside AI inference — 12-module interactive sandbox |
| [api.sygnliq.com](https://api.sygnliq.com) | Agent-paid market data + backtest forensics — x402, USDC per call on Base |
| [smartaiscan.com](https://smartaiscan.com) | AI-readiness scans + digital products |
| [stoicdash.com](https://stoicdash.com) | Compose your TV — calm dashboards for public screens |
| [mishwar.us](https://mishwar.us) | The Las Vegas club night where the ticketing engine was born |

## Open source

- [nightbrain](https://github.com/nhantour/nightbrain) — wake up to a briefing
  your second brain wrote overnight. Local-first (ollama on a CPU box),
  stdlib-only Python, honest empty days by design. MIT.

## How this works

Everything runs on one home server ("the cube") behind Cloudflare tunnels:
systemd user services, Caddy, Postgres, plain files. A nightly pipeline
(nightbrain — I dogfood it) briefs me every morning from real signals. The
operating rule across all of it: **never dress up a quiet day** — in
briefings, on landing pages, or in a backtest.

📫 hello@intelixsystems.com
