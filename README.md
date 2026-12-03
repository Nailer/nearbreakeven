<p align="center">
  <img src="brand/nearbreakeven-logo-light.png" alt="NEAR Breakeven" width="420" />
</p>

<p align="center">
  <b>An investment thesis for NEAR that you can rebuild with one command and verify on NEAR itself.</b><br />
  NEAR HACKATHON 2026 · Investment Thesis track
</p>

<p align="center">
  <a href="https://nearbreakeven.vercel.app"><b>Live site</b></a> ·
  <a href="https://nearbreakeven.vercel.app/verify">Re-run it in your browser</a> ·
  <a href="https://nearbreakeven.vercel.app/for-near">What it is worth to NEAR</a> ·
  <a href="THESIS.md">THESIS.md</a> ·
  <a href="https://testnet.nearblocks.io/address/ledger.nearbreakeven.testnet">Ledger contract</a> ·
  <a href="#demo-video">Demo video</a>
</p>

<p align="center">
  <img src="brand/nearbreakeven-banner-1200x630.png" alt="NEAR Intents now pays for 15.7% of every new NEAR" width="760" />
</p>

> **What was submitted.** The hackathon submission is commit [`7dc42fe`](https://github.com/Nailer/nearbreakeven/tree/hackathon-submission), tagged [`hackathon-submission`](https://github.com/Nailer/nearbreakeven/tree/hackathon-submission) (13 Nov 2026). Since then `main` has two kinds of commits: the daily job's data commits (`Daily run: …`), which is the product working as built, and the changes NearBlocks forced when it switched its API v1 off on 22 Nov 2026 ([CHANGELOG](CHANGELOG.md), [docs/SOURCES-V3.md](docs/SOURCES-V3.md)). [Compare the two](https://github.com/Nailer/nearbreakeven/compare/hackathon-submission...main).

---

## The thesis in one minute

**NEAR is becoming a cross-chain toll business, and the toll already pays for 15.7% of every new NEAR.**

Since the July 2024 peak, NEAR's daily active accounts fell **96.8%** and transactions **91.9%**. The usual scoreboard says NEAR is dying. Over the same stretch, NEAR Intents (the layer that settles swaps between chains) became NEAR's main source of revenue, and NEAR uses that revenue to buy NEAR back. The right scoreboard is **coverage**: how much of the dollar value of newly issued NEAR that Intents revenue pays for.

| Run #0, the hackathon submission: last 30 days, data through 12 Nov 2026 (the newest run is in [THESIS.md](THESIS.md) and on the site) | |
|---|---|
| NEAR Intents revenue kept by NEAR | **$1.84M** (4.87 bps of $3.77B volume) |
| Gas paid on the whole NEAR L1 | **$131.5K**, 13.97× less |
| Dollar value of newly issued NEAR | **$11.73M** (2.47% a year, halved in Oct 2025) |
| **Coverage** | **15.7%**, and 18.1% over 90 days against 11.2% the 90 days before |
| Breakeven | Intents volume of **$803.6M a day**, 6.39× today, at today's take rate and price |
| Verdict | **HOLDS**, 4 of 4 tests pass |

Every number above is produced by `pnpm thesis` from three free public sources. The run is anchored on NEAR testnet, and anyone can re-run it and record on chain whether they got the same numbers. Full text with the evidence for and against: **[THESIS.md](THESIS.md)**.

> Research for a hackathon, not investment advice.

## What the data shows

1. **The headline metric is broken.** Daily active accounts, the number most NEAR dashboards lead with, fell 97% while NEAR's price rose 279% from its February 2026 low. Over the last 12 months, monthly changes in activity and price have a correlation of **−0.31**. Gas paid per active account rose **6×**, which fits a network that lost airdrop and bot traffic. Activity is the wrong scoreboard.
2. **NEAR's revenue moved off its own chain.** NEAR Intents earns NEAR **14×** more than all L1 gas, and the money comes from swaps between *other* chains, so activity on NEAR's own chain no longer measures it. NEAR Breakeven measures it against the cost of issuance, with four tests that can fail.
3. **Most "evidence" in this track cannot be re-run by a judge.** The suggested sources need a Google Cloud bill (BigQuery) or a partner key (Intents Explorer). NEAR Breakeven uses only keyless sources and proves reproducibility *on NEAR*: the snapshot and results hashes of every run are anchored in an append-only contract, and the contract itself checks anyone's re-run.

## Check it in 5 minutes

| Do this | You should see |
|---|---|
| Open **https://nearbreakeven.vercel.app** | The verdict, the coverage tape (15.7%) and a live card reading the newest run from `ledger.nearbreakeven.testnet` |
| Go to **Re-run and verify**, press **Start the re-run** | In about 5 s your browser hashes the pinned data file, recomputes every number and shows **Same numbers, to the last byte** (both hashes match the ones on NEAR). Then it asks NearBlocks, DefiLlama and NEAR's archival RPC again and lists any value they revised since (for run #0: five DefiLlama values from 8 to 12 Nov; verdict unchanged) |
| (Optional) connect a testnet wallet and press **Record my re-run on NEAR** | A transaction to `attest`; the contract stores `results_matches: true` under your account, and the live feed shows it |
| `git clone https://github.com/Nailer/nearbreakeven && cd nearbreakeven && pnpm install && pnpm verify` | The CLI reads the newest run from NEAR, prints `MATCH` for the data hash and the results hash (exit code 0), then re-fetches every source at the pinned block and lists what the sources revised since, with the verdict on today's data |
| `pnpm thesis` | Rebuilds every number from raw data for the newest settled day (3 days back), rewrites `THESIS.md`, prints the four tests and the verdict |
| Open **https://nearbreakeven.vercel.app/for-near** | What each lever is worth to NEAR (per \$1M swapped, per \$100M a day of volume, per basis point), who uses the tracker, and how it pays for itself |
| `pnpm test` and `cd contract && cargo test` | 53 TypeScript tests and 11 contract tests pass, including one that reproduces anchored run #0 byte for byte |

No account, API key or wallet is needed for any step except the optional attestation.

## How it works

```mermaid
flowchart LR
  subgraph Sources["Public sources: free, no key"]
    NB["NearBlocks<br/>daily chain stats"]
    DL["DefiLlama<br/>NEAR Intents volume,<br/>fees, revenue"]
    RPC["NEAR mainnet<br/>archival RPC<br/>(pinned block)"]
  end
  subgraph Engine["@nearbreakeven/evidence (Node and browser)"]
    N["Normalize<br/>(exact integer units)"] --> S["Snapshot<br/>canonical JSON"]
    S --> H1["SHA-256<br/>snapshot hash"]
    S --> M["Metrics<br/>(+ − × ÷ √ only)"]
    M --> C["Four claims<br/>and their tests"]
    C --> V["Verdict<br/>HOLDS / UNDER PRESSURE / BROKEN"]
    V --> H2["SHA-256<br/>results hash"]
  end
  NB --> N
  DL --> N
  RPC --> N
  H1 --> L
  H2 --> L
  subgraph NEAR["NEAR testnet"]
    L[("ledger.nearbreakeven.testnet<br/>append-only runs<br/>+ attestations")]
  end
  H2 --> T["THESIS.md<br/>and the website"]
```

**1. Pin.** A run picks a day (`asOf`, the newest UTC day that is at least 3 days old, so the sources have settled) and a NEAR mainnet block. It fetches the NearBlocks daily series and DefiLlama's NEAR Intents series up to that day (from the NearBlocks API v3 switch on, the L1 days already in the previous anchored run come from that run's file, checked against its hash on NEAR, and only the newer days are fetched; see [docs/SOURCES-V3.md](docs/SOURCES-V3.md)), and reads the protocol's inflation parameters, the total supply and the Intents buyback wallet from an archival node *at that block*. Re-reading the same block always returns the same values.

**2. Normalize and hash.** Raw responses become plain rows with exact units (yoctoNEAR is converted with integer arithmetic, dollars are rounded to cents). The snapshot is serialized as canonical JSON (sorted keys, no whitespace) and hashed with SHA-256 through WebCrypto, which gives identical bytes in Node and in every browser.

**3. Compute.** [`metrics.ts`](packages/evidence/src/metrics.ts) turns the snapshot into every number on the site. It uses only + − × ÷ and square root, then rounds, so floating-point results are identical on any machine. Missing days are an error, never a guess.

**4. Test.** [`evaluateClaims`](packages/evidence/src/metrics.ts) checks four claims against thresholds fixed before the first anchored run. One failure makes the verdict UNDER PRESSURE; two make it BROKEN.

**5. Anchor.** `pnpm anchor` sends the snapshot hash, results hash, claims, verdict and git commit to [`ledger.nearbreakeven.testnet`](contract/src/lib.rs). The contract refuses any run that is not dated after the last one, so a broken thesis cannot be quietly replaced.

**6. Re-run and attest.** Anyone re-runs from the live sources or from the pinned snapshot, then calls `attest` with their hashes. The contract, not our code, compares them with the anchored run and stores `results_matches` and `snapshot_matches` under the attester's account.

```mermaid
sequenceDiagram
  autonumber
  participant J as Judge's browser
  participant L as ledger.nearbreakeven.testnet
  participant S as NearBlocks, DefiLlama,<br/>NEAR archival RPC
  participant W as Judge's NEAR wallet
  J->>L: latest_run() (view, no key)
  L-->>J: run #0: asOf, pinned block, both hashes, verdict
  J->>J: hash the pinned data file → compute → hash
  J->>J: compare with the anchored hashes (code check: MATCH / DIFFERENT)
  J->>S: fetch every series up to asOf; read chain at the pinned block
  S-->>J: raw data
  J->>J: diff against the pinned file (data check: every revised value)
  J->>W: attest(run 0, my hashes) + 0.01 NEAR storage
  W->>L: signed transaction
  L->>L: results_matches = (mine == anchored)
  L-->>J: attestation stored, event emitted
```

### One re-run, two separate checks

| Check | Data comes from | A match proves | A mismatch means |
|---|---|---|---|
| **Code** (decides the exit code and the on-chain `results_matches`) | The exact file the run used ([`data/snapshots/`](data/snapshots)), whose hash must equal the anchored data hash | The anchored results come from that data and this code | The code changed |
| **Data** | Every source fetched again, chain read at the pinned block | The sources still serve the same history | A source revised a value; each one is listed (`pnpm drift`) with the verdict on today's data |

Aggregators keep filling in recent days. On 13 Nov 2026 DefiLlama raised the 12 Nov NEAR Intents fees from \$16.6K to \$257.5K, after run #0 was pinned. So runs now pin a day only once it is 3 days old (`SETTLE_DAYS`), and the re-run reports drift instead of hiding it. For run #0 the revisions move 30-day coverage from 15.66% to 15.71%; the verdict stays HOLDS.

### Where every number comes from

| Metric | Source and field | Formula |
|---|---|---|
| Active accounts, transactions | NearBlocks `/v1/charts`: `active_accounts`, `txns`; from API v3, `/address-stats` `active_accounts − meta_accounts` and `/txn-stats` `txns` | 30-day average; peak = highest 30-day average since Jan 2024 |
| L1 gas fees | NearBlocks `txn_fee_usd`, `txn_fee`; from API v3, `/txn-stats` `txn_fee` × that day's price | 30-day sum |
| New NEAR issued | NearBlocks `total_supply` (v3: `/block-stats`) | Day-on-day change in total supply (already net of burned gas) |
| Value of new NEAR | NearBlocks `total_supply`, `near_price` (v3: `/price-stats`) | Σ (new NEAR that day × that day's price) |
| Intents volume, fees, revenue | DefiLlama `near-intents` dailyVolume, dailyFees, dailyRevenue | 30- and 90-day sums |
| **Coverage** | the two above | Intents revenue ÷ value of new NEAR |
| Breakeven volume | the two above | (value of new NEAR per day) ÷ (revenue ÷ volume) |
| Quarters to breakeven | the two above | Smallest q with coverage90 × (coverage90 ÷ coveragePrev90)^q ≥ 1 (loop, no logarithms) |
| Price vs activity | NearBlocks | Pearson r of month-on-month % changes, last 12 complete months |
| Inflation before / after | NEAR RPC `EXPERIMENTAL_protocol_config` at blocks 165,000,000 and the pinned block | `max_inflation_rate` (1/20 → 1/40) |
| Supply cross-check | NEAR RPC `block` header `total_supply` vs NearBlocks | % difference (0.004%) |
| Buyback wallet | NEAR RPC `view_account` `buybacks.multisignature.near` at the pinned block | balance |

More detail: [docs/METHODOLOGY.md](docs/METHODOLOGY.md).

## The four tests

| | Claim | Passes if | Run #0 |
|---|---|---|---|
| C1 | NEAR's revenue engine has moved from L1 gas to NEAR Intents | Intents revenue (30 d) ≥ 5 × L1 gas fees (30 d) | 13.97× ✅ |
| C2 | Intents revenue covers a growing share of new issuance | Coverage over the last 90 days > the 90 days before | 18.1% vs 11.2% ✅ |
| C3 | At the current pace, Intents pays for all new issuance within two years | Repeating last quarter's coverage growth reaches 100% within 8 quarters | 4 quarters ✅ |
| C4 | Price no longer follows L1 activity | Correlation of monthly changes, last 12 months, < 0.3 | r = −0.307 ✅ |

The thresholds were set on 13 Nov 2026 after a first look at the data, and before the first run was anchored. They are constants in the code ([`THRESHOLDS`](packages/evidence/src/metrics.ts)) and the anchored runs record the git commit that produced them, so any later change is visible.

**The evidence against is part of the thesis**, not a footnote: one quarter is a thin base for C3; buybacks are not burns (bought NEAR stays in total supply); price sits in the denominator; revenue arrives in lumps; the users may really be gone; the take rate can be competed away. Each is spelled out with numbers in [THESIS.md](THESIS.md#evidence-against).

## What it is worth to NEAR

At the last 30 days' pace NEAR Intents earns NEAR about **\$22.3M a year** against **\$142.7M a year** of new NEAR. The [For NEAR page](https://nearbreakeven.vercel.app/for-near) prices each lever from the anchored run ([`value.ts`](packages/evidence/src/value.ts), tested):

| Lever | Change | Effect on coverage (15.7% today) |
|---|---|---|
| Intents volume | +\$100M a day (today \$125.8M) | +12.4 points (\$48.7K a day; NEAR keeps \$487 of each \$1M swapped) |
| Take rate | +1 basis point (today 4.87) | +3.2 points (\$12.6K a day) |
| Issuance | halved again (it was halved at the end of October 2025) | +15.7 points |
| NEAR price | +\$1 | −2.9 points (88,704 more dollars of issuance a day) |

These are arithmetic on one run, not forecasts. They give House of Stake voters, investors and the NEAR Intents team one shared, checkable unit for what a proposal or a growth target is worth.

## Business model and sustainability

The tracker stays free; paid products sit on top and every one settles on NEAR. Prices for the planned rows are not set.

| What | Who pays | What NEAR gets | Status |
|---|---|---|---|
| The NEAR thesis, dashboard and data feed | Nobody; a public good funded by ecosystem grants (House of Stake, NEAR Foundation) | A checkable investment case for NEAR | Live |
| Attestations on the ledger | Each attester, 0.01 NEAR for their own storage | Transactions and NEAR locked for storage; no cost to us per user | Live on testnet |
| Evidence ledger for other theses | Funds, DAOs and research desks that anchor their own claims and kill criteria on NEAR mainnet, per run, in NEAR | Mainnet transactions, NEAR locked for storage, NEAR bought to pay | Planned |
| Claim alerts | Subscribers, when a claim flips or coverage crosses a level, paying from any chain through NEAR Intents | Each payment pays NEAR's Intents fee, so the product adds to the metric it tracks | Planned |

Running costs today are close to zero: a static site, keyless public APIs, a free GitHub Action and testnet gas.

## Use the data

Every run is plain JSON with a stable schema (`nearbreakeven/results@1`), free and keyless:

```bash
curl https://raw.githubusercontent.com/Nailer/nearbreakeven/main/data/latest.json                        # newest run: day, block, hashes, verdict
curl https://raw.githubusercontent.com/Nailer/nearbreakeven/main/data/snapshots/2026-11-12/results.json  # every metric, claim and month
near contract call-function as-read-only ledger.nearbreakeven.testnet latest_run json-args {} network-config testnet now  # the same run, from NEAR
```

## Use cases

- **Investors and judges** check a thesis instead of trusting it: one click re-runs every number, and the result is recorded under their own NEAR account.
- **NEAR Foundation, House of Stake and veNEAR voters** get an independent, falsifiable tracker of whether Intents buybacks are catching up with issuance, a question that comes up in every tokenomics debate.
- **Analysts and research desks** reuse the pattern: pinned snapshot → canonical hash → append-only anchor on NEAR → public attestations. `@nearbreakeven/evidence` shows how; swap the sources and the claims.
- **DAOs** pre-commit kill criteria for a strategy and let the chain hold them to it: a run that breaks the thesis cannot be deleted later.
- **Journalists and educators** cite a run by its hash and block, and any reader can reproduce that exact figure years later from the pinned snapshot.

## Hackathon tracks

| Track | Why it fits |
|---|---|
| `thesis` (primary) | A long-term thesis for NEAR backed by on-chain analytics, a live dashboard and a model anyone can re-run with one command. It answers every item in the track prompt: queries for active accounts, transactions and contract fees; NEAR Intents volume; one command that rebuilds every chart from raw data; a dashboard showing each chart, its source and one plain sentence; `THESIS.md` with the claim, evidence for, evidence against and what would change our mind; and no invented numbers (a missing day stops the run). It adds what the prompt only implies: evidence a judge can reproduce without paying for BigQuery or holding a partner key, with every run anchored and checkable on NEAR. |
| `open` | A new primitive that fits no single category: verifiable, append-only research on NEAR, where the chain records both the claim and every independent re-run. |
| `defi` | The thesis is a protocol-revenue analysis of NEAR Intents, the settlement layer the DeFi track builds on: take rate, revenue, buybacks and the volume needed to cover issuance. |

## What is real

| | Status |
|---|---|
| Data | Real mainnet data from NearBlocks, DefiLlama and NEAR's archival RPC: through 12 Nov 2026 in run #0, and through three days ago in the newest daily run |
| Ledger contract | Deployed on NEAR **testnet** at `ledger.nearbreakeven.testnet` ([code](contract/src/lib.rs)); run #0 anchored on 13 Nov 2026 and a new run every day since. Code upgraded once, on 13 Nov 2026, to refund deposits above 0.01 NEAR ([transaction](https://testnet.nearblocks.io/txns/5aPe4rf55FmLbA11n7AKJT5ar8GjSt83XdeLkJ1bUWXs)); the stored runs and attestations were kept. Who can upgrade it, and how a mainnet ledger would lock that: [SECURITY.md](docs/SECURITY.md) |
| Re-runs | Two re-runs of run #0 recorded on chain, both `results_matches: true`: one from the command line (`rerun.nearbreakeven.testnet`) and one from a real Meteor wallet in the browser (`itup.testnet`, [transaction](https://testnet.nearblocks.io/txns/2guJAijVEZ3Hgn83R6gM8sEdM74kPvR5Zzk6CP7aKpYB)) |
| Live site | https://nearbreakeven.vercel.app, fully static: the browser does all the work, there is no backend to trust |
| Daily runs | A GitHub Action rebuilds the thesis every day for the newest settled day, anchors the new run and commits the data, using the publisher's testnet key from the `NEAR_KEYS` repository secret; the site reads the newest committed run. Because of the 3-day settle rule, the first daily anchor after run #0 landed on 16 Nov 2026 (data through 13 Nov). Since 22 Nov 2026, when NearBlocks switched API v1 off, each run takes its history from the previous run's file (checked against its hash on NEAR) and only the new days from NearBlocks API v3 ([docs/SOURCES-V3.md](docs/SOURCES-V3.md)) |
| Mainnet | The ledger runs on testnet (hackathon rule Q-010 allows it). The data it describes is mainnet |

### Limits we state up front

- The thesis cannot see **who** trades through Intents or how concentrated volume is (that needs the partner-only Intents Explorer API), or tell bots from people in active accounts (that needs per-account analysis). [THESIS.md](THESIS.md#what-this-data-cannot-measure) lists what is out of reach.
- DefiLlama's revenue series follows sweeps into NEAR's revenue wallets, so it arrives in lumps. The 90-day windows smooth it; the buyback wallet balance is read from the chain as a cross-check.
- A live re-run matches only while the sources keep their history unchanged. If one revises a past day, the snapshot hash shows it, and the pinned snapshot still proves the code.

## Repository layout

```
packages/evidence/   The engine: sources, normalization, canonical hashing, metrics, claims, thesis text, ledger client.
                     The same code runs in Node (CLI) and in the browser (site). 36 tests with the web app.
contract/            breakeven-ledger: NEAR smart contract (Rust, near-sdk 5.29). 11 unit tests.
apps/web/            The site (React 19, Vite 7): thesis in brief, evidence, full thesis, for NEAR, re-run and verify.
scripts/             thesis (rebuild), verify (code + data check, optional attest), drift, anchor (publish a run), ledger, latest-anchored.
data/                Pinned snapshots and results of every run, plus latest.json.
THESIS.md            Generated by pnpm thesis. Never edited by hand.
docs/                METHODOLOGY.md, SECURITY.md, DEPLOYMENT.md.
.github/workflows/   ci.yml (lint, tests, typecheck, build, reproduce run, contract tests), daily-run.yml.
```

## Commands

Requires Node 22+ and pnpm 10.

```bash
pnpm install
pnpm thesis                          # rebuild every number from raw public data (newest settled day)
pnpm thesis --as-of 2026-11-12 --block 224351751   # re-run a pinned run exactly
pnpm verify                          # code check against the run on NEAR, then list what the sources revised since
pnpm verify --snapshot               # code check only
pnpm drift                           # every value the sources revised since the latest pinned snapshot
pnpm ledger                          # run count and latest run, read from NEAR
pnpm verify --attest you.testnet     # also record the result on chain (testnet key in ~/.near-credentials)
pnpm dev                             # the site at http://localhost:5174
pnpm test && pnpm typecheck && pnpm lint
cd contract && cargo test            # contract tests
```

## The ledger contract

`ledger.nearbreakeven.testnet`, owner `nearbreakeven.testnet`. Source: [contract/src/lib.rs](contract/src/lib.rs).

| Method | Who | Does |
|---|---|---|
| `publish_run(as_of, source_block, snapshot_sha256, results_sha256, verdict, claims, metrics, code)` | owner | Appends a run. Dates must strictly increase. Validates hashes, verdict and claim count. |
| `attest(run_id, snapshot_sha256, results_sha256, method, note?)` | anyone, 0.01 NEAR for storage (anything above is refunded) | Stores the attester's hashes and the contract's own comparison: `results_matches`, `snapshot_matches`. One per account per run. |
| `latest_run`, `get_run`, `list_runs`, `list_attestations`, `get_attestation`, `run_count`, `get_owner` | view | Read the ledger |

Each write emits a NEP-297 event (`EVENT_JSON:{"standard":"nearbreakeven",...}`).

## Security

Testnet only. No private key is in this repository: scripts read keys from `NEAR_KEYS` (an environment variable or GitHub secret) or the local NEAR CLI keychain. The site has no backend and handles no keys; wallets sign in their own windows. The contract is append-only and owner-gated for publishing; attestations are open but rate-limited by a storage deposit and one per account per run. See [docs/SECURITY.md](docs/SECURITY.md).

## Built during the hackathon

All code in this repository was written on 13 Nov 2026, during NEAR HACKATHON (rule Q-001). Open-source libraries used (rule Q-005): React, Vite, near-api-js, @near-wallet-selector, near-sdk-rs, Lenis, Vitest, Biome. The small wallet helper in `apps/web/src/lib/wallet.ts` was adapted from our own AccountKit project (below). Data: NearBlocks, DefiLlama, NEAR RPC via FastNEAR. AI assistance: written with Claude.

## Demo video

The demo video (1:59, with subtitles) is in the project's post on X: https://x.com/EmmanuelAje7/status/2121362415396761858. It shows the loophole in the usual NEAR scoreboard, the thesis, a re-run in the browser, a real Meteor wallet attestation on testnet and the transaction on NearBlocks.

## Also by the same author at NEAR HACKATHON

**[AccountKit](https://github.com/Nailer/accountkit)** ([live](https://accountkit.vercel.app)): a TypeScript SDK for House of Stake Top Level Accounts (NFTs that are real NEAR accounts), with the Clubhouse demo app. The two projects are independent: they share no runtime code, contracts or deployments (the wallet helper above was copied once and adapted, not imported).

## License

MIT. See [LICENSE](LICENSE).
