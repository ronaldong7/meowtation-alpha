# MEOWTATION Alpha Tester Guide v26

## Safety notice

- This test runs in **guest mode**. No wallet connection is required.
- It does not involve real money, real SOL, real NFTs, or real external-market trades.
- Cats, balances, listings, bids, and pool funds are simulated browser data.
- **Never enter a seed phrase or private key.** The game and feedback forms do not ask for them.
- Do not send personal information such as your name, email, phone number, or wallet address.

## One-minute start

1. Open `play/index.html` in a browser.
2. Read the alpha safety notice on the first screen.
3. Select **Meet my cat** to adopt one cat.
4. Check its breed, eye and coat colors, styling, and personality, then name it.
5. Review the odds and Star Candy cost, then try **Evolve**.
6. Decide whether to keep evolving or list the cat for rehoming.

Adoption is shown as a **$7-equivalent** game rule, but no real payment occurs in the alpha. The SOL balance is simulated.

## Core rules

### One active cat

You can have only one active cat for evolution at a time. Graduated cats at +15 or higher can be kept as multiple trophies, but only one cat can be active for evolution.

### Adoption odds

There are 100 cat types in total.

| Category | Types | Adoption chance |
|---|---:|---:|
| Common | 85 | 92% |
| Hidden | 14 | 7.7% |
| God HARU | 1 | 0.3% |

The number of types is separate from the appearance chance. Every cat, regardless of category, has a **0.5% chance of odd eyes**, with random left/right colors and order. Eye color, coat color, and styling vary by individual, even within the same breed.

### Star Candies and evolution

- One Star Candy represents $1 in the game rules.
- Evolution requires **current level + 1** candies.
  - +0 → +1: 1 candy
  - +10 → +11: 11 candies
  - +19 → +20: 20 candies
- Star Candies are not inventory. They are a display unit used only at the moment of evolution; they cannot be traded or kept as a balance.
- No real SOL payment occurs in the alpha.

### Evolution outcomes

There are only three outcomes:

- **Success:** the cat evolves to the next level.
- **Sulk:** the level stays the same.
- **Ran away:** the cat leaves home and the active slot becomes empty.

There is no level decrease. Running away first appears at +7 → +8. Full odds are available in the in-game odds table.

Representative odds are shown as success / sulk / ran away:

| Evolution | Common | Hidden | God |
|---|---:|---:|---:|
| +0 → +1 | 100 / 0 / 0 | 100 / 0 / 0 | 100 / 0 / 0 |
| +7 → +8 | 47 / 50 / 3 | 45 / 50 / 5 | 47 / 50 / 3 |
| +14 → +15 | 30 / 64 / 6 | 28 / 64 / 8 | 12 / 64 / 24 |
| +19 → +20 | 21 / 63 / 16 | 19 / 63 / 18 | 5 / 63 / 32 |

Hidden cats have a success chance 2 percentage points lower than Common cats. The reduced chance moves to ran away when that outcome exists, otherwise to sulk. God HARU becomes much harder from +10 → +11 onward.

### Graduation at +15

A successful evolution to +15 makes the cat **graduated**.

- Graduation means the cat qualifies to enter the world beyond the game.
- The cat does not disappear and can keep evolving to +20.
- Graduated cats can be kept as multiple trophies.
- In the final rules, external trades must go through an approved marketplace; direct wallet-to-wallet transfers stay locked.
- **The external-market gate is closed in the alpha.** Real Magic Eden or Tensor listing and trading are unavailable.

### Market, Catdex, and records

- **Adoption Market:** browse simulated listings, floor price, top offer, recent sales, traits, offers, and bids.
- **Catdex:** review discovered cats, breeds, and traits.
- **Records:** check best evolution, adoption, rehome, runaway, and activity history.
- **Records & Ops:** check notifications, transparency information, alpha status, authority status, and the external-market gate.

Market fee rules are maker 0%, taker 2%, and royalty 1%. No real fees are collected in the alpha. A purchased cat must attempt evolution once before it can be listed again. The liquidity pool may be closed by default.

## Ten-minute test scenario

Follow this sequence. If your cat runs away, adopt another cat and continue.

### Minutes 0–2: First impression and adoption

1. Check whether the first screen makes the next action clear without explanation.
2. Adopt a cat and review its name, breed, eye and coat colors, styling, and personality.
3. Look at whether the whiskers, markings, tail, and eye color feel natural.

### Minutes 2–5: Evolution

1. Review the success, sulk, and ran-away odds and the Star Candy cost before evolving.
2. Attempt evolution at least three times.
3. Check whether success, sulk, and ran-away presentations are understandable and emotionally clear.
4. Look for visible appearance changes as the level rises.

### Minutes 5–8: Market

1. Browse listing cards and price displays in the Adoption Market.
2. Open a cat detail view and check traits, eye and coat colors, styling, and ownership history.
3. Try one of listing, making an offer, or bidding. No real trade occurs.
4. Consider whether money is shown too aggressively and whether required amounts are clear enough.

### Minutes 8–10: Catdex and records

1. Compare your discovered cat with other breeds in the Catdex.
2. Check the growth album, evolution history, and runaway records.
3. Note whether you want to play again and which moment you remember most.

## Optional tasks

Try one or more of these if you have time:

- Switch the language to Korean and review the first screen and market text.
- Evolve a cat to +5 or higher and compare appearance changes.
- Search or filter the market by odd eyes, eye color, or styling.
- Change a listing price and review fee and net-received displays.
- Open the share card or growth album.
- Open the game on both phone and desktop and compare layouts.

## Known limitations

- Listings, sellers, offers, bids, sales, owners, and pool funds are simulated.
- Your current cat is not a real NFT and is stored only in the browser.
- The Devnet program is deployed, its Config/collection are
  initialized, and a smoke test (test mint, evolution, in-game listing
  and purchase transfer) has passed. Minting, the liquidity pool, and
  the external-market gate are currently closed, and this alpha stays
  guest-mode simulated data with no real assets.
- NFT metadata is served by an HTTPS gateway with the manifest hash
  pinned on-chain (verified state: `pinned`).
- Displayed SOL prices are for presentation only and are not real payment prices.
- Clearing browser storage may erase progress.

## Sending feedback

Use the **Alpha feedback** template via [GitHub Issues](https://github.com/ronaldong7/meowtation-alpha/issues/new/choose), or copy and complete `docs/feedback-form-ko-en.txt` and paste it into an issue. Do not include personal information. For bugs, use the **Bug report** template or `docs/bug-report-ko-en.txt` and attach a screenshot if possible. Cover any personal or wallet information visible in screenshots before sending them.
