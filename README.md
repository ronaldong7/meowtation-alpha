# MEOWTATION 냥진화 — Playable Alpha

**Adopt one cat. Evolve it to +20.**

MEOWTATION is a cat-evolution collecting game in development. You adopt a
single cat, then decide again and again: evolve it one more level, or
rehome it in the adoption market while it is still yours. Every evolution
attempt shows its odds up front and ends in one of three outcomes —
**success** (level up), **sulk** (level unchanged), or **runaway** (the
cat leaves home). At **+15** a cat *graduates*: it earns the right to
leave the in-game world, and can keep evolving to +20 as a trophy.

This repository hosts the **guest-mode alpha test build** and tester
materials. It is a real, playable prototype we use to gather feedback on
the core loop, the art, and the market UI before any on-chain launch.

한국어 안내는 [README.ko.md](README.ko.md)를 보세요.

![Alpha desktop](assets/screenshots/alpha-desktop-v26.png)

| Mobile | Adoption market |
|---|---|
| ![Alpha mobile](assets/screenshots/alpha-mobile-v26.png) | ![Market](assets/screenshots/market-mobile.png) |

## Play the alpha

- **On GitHub Pages:** open <https://ronaldong7.github.io/meowtation-alpha/> and choose
  **Play the alpha**. The landing page links to [`play/`](play/), where the
  guest-mode build runs directly in your browser.
- **From a local copy:** open [`play/index.html`](play/index.html) — a single
  self-contained HTML file. No install, no build step.

The game auto-detects your system language (Korean, Japanese, Chinese,
Spanish; English otherwise) and lets you switch manually.

## Safety first — please read

- This alpha runs in **guest mode**. **No wallet connection is required.**
- It does **not** involve real money, real SOL, real NFTs, or real
  external-market trades. Cats, balances, listings, bids, and pool funds
  are **simulated data stored in your browser**.
- **Never enter a seed phrase or private key** anywhere in this game or
  in feedback. Nothing here will ever ask for one.
- No rewards, airdrops, or NFT grants are promised for testing.
- Clearing your browser storage may erase your alpha progress.

## Core rules (alpha v26)

- **One active cat.** You evolve one cat at a time. Graduated (+15) cats
  can be kept as multiple trophies, but only one cat is active.
- **100 cat types:** 85 common (92% adoption chance), 14 hidden (7.7%),
  and 1 god cat, HARU (0.3%). Every cat also has a 0.5% chance of odd
  eyes, and eye/coat colors and styling vary by individual.
- **Star Candies:** evolving costs *current level + 1* candies
  (1 candy = $1 in the game rules). Candies are spent at the moment of
  evolution only — they are not inventory and cannot be traded.
- **Odds are shown before you commit.** Runaway risk starts at +7 → +8
  and grows at higher levels. There is no level-down.
- **+15 graduation:** a graduated cat may eventually trade on approved
  external marketplaces (through the marketplace only — direct
  wallet-to-wallet transfers stay locked). In this alpha the
  external-market gate is **closed**; no real external listing or trading
  is possible.
- **Market:** simulated listings, offers, bids, trait floors, and recent
  sales. Fee rules are maker 0% / taker 2% / royalty 1%; no real fees
  are charged in the alpha. A cat you buy must attempt one evolution
  before it can be relisted.

## Known limitations

- Listings, sellers, offers, bids, sales, owners, and pool funds are
  simulated; alpha cats are not real NFTs and live only in your browser.
- The Solana Devnet program **is deployed** and its Config/collection are
  initialized. A Devnet smoke test (test mint, evolution +0 → +1,
  in-game listing and purchase transfer, authenticity verification,
  relist and direct-transfer blocking) has passed. However, minting,
  the liquidity pool, and the external-market gate are currently
  **closed**, and this alpha build itself stays guest-mode simulated
  data — it does not mint or trade real assets.
- NFT metadata is served by a deterministic HTTPS gateway with the
  manifest hash pinned on-chain (verified state: `pinned`).
- Displayed SOL prices are for presentation only, not payment quotes.
- Long breed descriptions are not yet fully translated in every language.

## Tester guides & feedback

- [Tester guide (한국어)](docs/tester-guide-ko.md) ·
  [Tester guide (English)](docs/tester-guide-en.md) — a 10-minute test
  scenario plus optional tasks.
- [Feedback form (KO/EN)](docs/feedback-form-ko-en.txt) — anonymous;
  please do not include personal information.
- [Bug report form (KO/EN)](docs/bug-report-ko-en.txt)
- **Preferred:** [open a GitHub issue](https://github.com/ronaldong7/meowtation-alpha/issues/new/choose) using the
  **Alpha feedback** or **Bug report** template.

See [CONTRIBUTING.md](CONTRIBUTING.md) for how feedback is used, and
[SECURITY.md](SECURITY.md) for safety and reporting guidance.

## Rights

All rights reserved. This repository is published for alpha testing and
feedback only; see [NOTICE.md](NOTICE.md). No open-source license is
granted at this time.
