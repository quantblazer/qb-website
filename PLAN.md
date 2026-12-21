# Quant Blazer Website — Plan

## Goal
A public site for Quant Blazer that presents the new QB framework (the `QB Nautilus Pilot Project`
folder) and how its parts fit together:

1. **Data layer** (the data modules of `qb-pilot`, in its `data` container) — nightly Kraken daily
   candles kept as received, a NautilusTrader catalog in immutable, versioned snapshots, an end-of-day
   gate, published to Backblaze B2 and synced by dev machines. No trading key.
2. **Quant Blazer Pilot** (`qb-pilot`) — one Rust program and Docker image, run as a `data` container
   and a `pilot` and an `exec` container for each broker account: nightly data, backtests of every
   strategy, order tickets, sending, fill sync and live-versus-backtest comparison. Trading live on
   Kraken since 2026-11-26; futures (IQFeed data) on an Interactive Brokers paper account since
   December 2026.
3. **Strategy Kit and qb-dev** (`qb-strategy-kit`, `qb-dev`) — Python SDK and backtest worker on
   NautilusTrader, and the research CLI around it: new, backtest, check, robustness studies, holdout,
   view, package, portfolios, Claude Code plugin and MCP server.
**Dropped from the site on 2026-12-21:** qb-scout, the research bot (the owner dropped it; the wiki is
now written by hand). **Dropped on 2026-11-27** (owner's request): IQFeed Downloader, Kraken Downloader and
Quant Blazer Kraken Pilot. Real Test Pilot was dropped earlier, on 2026-11-07.

## Folder layout
```
index.html
styles.css
assets/logo.png   transparent, cropped logo (455x566, solid navy #0F2738)
PLAN.md           this file
```

## What is built
**Stack:** plain HTML and CSS. No JavaScript, no build step, no dependencies. Open `index.html` in a
browser. Served by GitHub Pages from `main`: https://quantblazer.github.io/qb-website/ (every push
to `main` republishes it).

**Design:** colours taken from the logo (navy ink on warm paper, one rust accent), system fonts, light
theme only. Responsive down to phone width.

**Page sections, in order:**

| Section | Content |
|---|---|
| Header | Wordmark and anchor links to each section (sticky) |
| Hero | Headline, one-paragraph summary, logo |
| How it fits | Diagram: Data layer → Strategy Kit and qb-dev → Quant Blazer Pilot → Broker accounts (Kraken live, Interactive Brokers on paper). Same package on the same data, same fills |
| Data layer | What it does, six points (raw never changes, snapshots, end-of-day gate, no survivorship bias, publish and sync, one folder per source), domain folder layout |
| Quant Blazer Pilot | Five nightly steps (data, backtest, ticket, approve, send and track), six "how it works" points, a futures paragraph (IQFeed data, Interactive Brokers on paper; 2026-12-21) |
| Strategy Kit and qb-dev | What they do, six points (gate, studies, holdout, view, portfolios, AI agent), example commands |
| Footer | Copyright, "not investment advice", NautilusTrader non-affiliation notice |

No status or roadmap list (owner's request, 2026-11-07).

**Source of the content:** the master `PLAN.md` and README, `qb-pilot/PLAN.md`, `qb-pilot/plans/data-toolkit.md` and `kraken-data.md`, `qb-dev` README and
PLAN, `qb-strategy-kit` README, checked on 2026-11-27 (qb-scout's section removed 2026-12-21). The site only claims what
those files say is built.

**Kept off the page on purpose:** the strategies themselves (names, rules, results), the server and
its provider, account region and caps, the paused hub (`qb-hub`) and the planned desktop app
(`qb-studio`). Every repository is private, so the page has no GitHub links.

## Open items
- **Contact.** No email, Substack or social links yet. Add them to the footer once decided.
- **Domain.** The site is on the `github.io` address; a custom domain needs a DNS record.
- **Screenshots.** The pilot's page or a qb-dev report would make the site more concrete.
- **Logo.** A true SVG would scale better than the current PNG.

## Ideas for later
- Writing section linked to the Substack, once there is a URL.
- Dark theme, once there is a light-coloured logo. The current mark is navy on transparency.
- Futures live at Interactive Brokers, once it trades live (the page says paper only, added 2026-12-21).
