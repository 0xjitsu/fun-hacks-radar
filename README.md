<div align="center">

# 📡 Fun Hacks Radar

**A static board of hackathons and creative open calls: filter by lane, mode and format, switch between cards and table, sort by deadline.**


[![License](https://img.shields.io/badge/license-see_README-lightgrey?style=flat-square&labelColor=0d1117)](#-license)
[![Stack](https://img.shields.io/badge/HTML_CSS_JS-E34F26?style=flat-square&labelColor=0d1117)](#-preview-locally)
[![Build](https://img.shields.io/badge/no_build_step-0b7d70?style=flat-square&labelColor=0d1117)](#-how-to-use)
[![Themes](https://img.shields.io/badge/day_%2F_night-6f42c1?style=flat-square&labelColor=0d1117)](#-how-to-use)
[![Agents](https://img.shields.io/badge/agent--cli-1f6feb?style=flat-square&labelColor=0d1117)](#-agent-cli)

[▶️ Preview](#preview) · [📸 Screenshots](#-screenshots) · [🚀 How to Use](#-how-to-use) · [🤖 For AI Agents](#-for-ai-agents)

</div>

<a id="preview"></a>

## ▶️ Preview

<div align="center">

<img src="docs/media/cards-desktop.png" width="800" alt="Fun Hacks Radar card grid: hackathon and open call cards with thumbnails, lane and mode chips, prize, deadlines and Apply links.">

</div>

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/table-desktop.png" alt="The dense table view with lane, mode and format filters and columns for prize, registration, deadline and countdown."></td>
    <td align="center" width="50%"><img src="docs/media/cards-night-desktop.png" alt="The card grid in the night theme."></td>
  </tr>
  <tr>
    <td align="center"><b>📋 Scan the dense table</b><br><sub>Lane, mode and format filters, with prize, registration, deadline and countdown.</sub></td>
    <td align="center"><b>🌙 Switch day and night</b><br><sub>Day and night themes in the harvest-heat palette.</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/media/cards-mobile.png" width="240" alt="The card grid on a phone."></td>
    <td width="50%"></td>
  </tr>
  <tr>
    <td align="center"><b>📱 Cards by default on mobile</b><br><sub>Cards are the default on small screens; your view choice is remembered.</sub></td>
    <td></td>
  </tr>
</table>

---

## Fun Hacks Radar

A static board of hackathons and creative open calls for Berna / 0xjitsu. Filter by lane, mode, and format. Switch between a card grid and a dense table. Sort by deadline, registration, prize, or name. Every row keeps an Apply link. Nothing on this site submits or registers for you.

Day and night themes follow the harvest-heat palette (soil, ember, rice-gold, new growth). The choice is stored in `localStorage` and, until you pick one, follows `prefers-color-scheme`.

## Preview locally

From this folder:

```bash
python3 -m http.server 8742
```

Open [http://127.0.0.1:8742](http://127.0.0.1:8742).

Any static server works (`npx serve .`). Opening `index.html` as a file will not load `data/opportunities.json`.

Cards are the default on small screens. The table is the default from about 1040px wide until you toggle a view; that choice is remembered.

## Deploy on Vercel (static)

The site is plain HTML, CSS, and JS. No build step and no environment variables.

1. Import the project in Vercel, or drag this folder onto [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other**.
3. Build command: leave empty.
4. Output directory: the project root (`.`).
5. Deploy.

`vercel.json` turns on clean URLs and a few response headers. `data/opportunities.json` is fetched at runtime from the same origin.

## Data

`data/opportunities.json` is the enriched board (20 calls). Field notes, FX rules, and the per-item image log are in `ENRICHMENT.md`.

Each item keeps the original seed fields and adds `format`, `mode` (`online`, `hybrid`, or `irl`), `prizeLabel`, `prizeAmountUsd`, `prizeAmountNote`, `registrationOpens`, `registrationCloses`, `registrationLabel`, `image`, and `imageCredit`.

Prize dollars are a sort key only (KRW ÷ 1350, EUR × 1.1, PLN ÷ 4, token face value when stated). Null amounts sort last. Registration dates come only from text already in the seed.

## Images

Eighteen WebP thumbnails live in `assets/images/`. Two calls have `image: null` and render as a gradient with initials:

- **ryo-chan-2026** — the page is a JS shell with no usable OG image
- **ai-horizons-parma** — the listing is PDF-only

No remote image URL is left in the page.

## Agent CLI

`bin/agent-cli` answers the lookups agents repeat here (repo layout, `vercel.json`, head meta tags, board items, upcoming and stale deadlines, data validation, live status). It is read-only, stdlib Python, and every subcommand takes `--help` and `--json`. Run `bin/agent-cli` for the list and `bin/agent-cli-selftest` to smoke-test it.

## 🚀 How to Use

### ⚡ Quick Start

```bash
git clone https://github.com/0xjitsu/fun-hacks-radar.git
cd fun-hacks-radar
python3 -m http.server 8742   # then open http://127.0.0.1:8742
```

### 🧭 Workflows

1. 🔎 **Search or filter** by lane (Code, Creative), mode (Online, Hybrid, IRL) and format.
2. 🔀 **Switch views** between the card grid and the dense table.
3. ↕️ **Sort** by deadline, registration, prize, or name, and hide expired calls if you like.
4. 📝 **Apply on the organizer's page.** Every row keeps an Apply link; nothing here submits or registers for you.

## 🤖 For AI Agents

- Start with this README; more notes are in [`AGENTS.md`](AGENTS.md).
- `bin/agent-cli` answers repeated lookups (board items, upcoming and stale deadlines, data validation, live status); every subcommand takes `--help` and `--json`.
- Board data: `data/opportunities.json`; enrichment notes: `ENRICHMENT.md`.
- README media lives in `docs/media/`.

## 📜 License

No license has been chosen for this repository yet, so no `LICENSE` file is included.

<div align="center">

**Find the call before it closes. 📡**

Made by [Berna Misa](https://github.com/0xjitsu)

</div>
