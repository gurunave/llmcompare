# LLM Compare

A visual side-by-side comparison of large language models — capability, price,
speed and context, for 280 models across 67 providers — 178 of them open-weights,
from cluster-scale MoEs down to models that fit on a laptop.

Everything is driven by one bundled file — `data/models.json` — so there are no API
keys, no backend and no network calls at runtime, beyond an optional Google
Analytics tag (see [Analytics](#analytics)) and the feedback page opening the
visitor's own email client.

## Pages

| Route | What it does |
|---|---|
| `/` | Browse: cost-vs-capability scatter over the whole catalog — either axis can be reframed onto any other metric (prices, individual benchmarks, speed, context, parameters) and reset back — plus a sortable, filterable table. Selection happens here. |
| `/timeline` | Release dates across the catalog, in three views: a release-date-vs-score scatter (capability index by default, reframeable onto any category or individual benchmark), a reverse-chronological feed grouped by month, and a sortable table — one shared search/provider/licence filter across all three. |
| `/compare` | The selection side by side: capability radar, benchmark bars with a leaderboard mode, and a spec table marking the best value per row. |
| `/models/[id]` | One page per model — headline stats, its own radar and benchmark bars, full specs, and the closest alternatives by price and capability. 280 statically generated pages. |
| `/recommend` | Four questions about task, budget, deployment target and context; hard constraints filter, cost and speed preferences rank. |
| `/hardware` | Pick a GPU, Mac, DGX node or custom rig from a searchable list (DGX Spark by default), a context length and how many people use it at once; every open-weight model is sized against it — weights, KV cache and overhead — showing what fits, at which quantization, and an estimated decode speed per user, in a table that sorts by capability, speed, footprint or size and filters by provider, speed, headroom, reasoning and image input. The footprint plot's capability axis can be reframed onto any single benchmark. |
| `/coverage` | Data coverage: how much of the catalog is actually measured. Headline density (published figures against every figure that could exist), then three views — every benchmark with the share of models reporting it and, expanded, the named lists of who does and does not; every model with the count and share of benchmarks it publishes; and a models × benchmarks matrix where a filled square is a published figure. Provider, category and tier filters narrow both pools, and every number is recomputed over what is left. |
| `/methodology` | Where the numbers come from, how blended price and the mean score are computed, what each radar axis means. |
| `/feedback` | A category (bug, feature request, data correction, general), a subject and a message. "Open email to send" builds a `mailto:` link — subject tagged `[category]` for a mail filter — and hands off to the visitor's own email client; nothing is sent from the page itself. |

A left rail carries the navigation and the selection tray, so models can be added
or dropped from any page; below `lg` it collapses into a drawer. A toggle in the
rail moves the navigation to a top bar instead, where the tray moves behind a
`Selection` button — it keeps every control it has in the rail rather than being
cut down to a row of chips. The choice persists in `localStorage` and is stamped
on the root as `data-nav` before first paint, so a reload never flashes the other
layout. It applies from `lg` up; below that the drawer is the better answer
either way.

### Selection state

The selection is shared across every route by `lib/selection.tsx`. It lives in the
`?m=` query **and** `localStorage`: a `?m=` link always wins on load so a shared
URL shows the sender's picks, and otherwise your last visit is restored. Links
between pages carry the current selection via `withSelection()`.

## Running it

```bash
npm install
npm run dev     # http://localhost:3000
```

```bash
npm run build && npm run start   # production build
npm run typecheck                # tsc --noEmit
```

## Deploying

### GitHub Pages (wired up)

`.github/workflows/deploy.yml` typechecks, builds a static export and publishes it
on every push to `main`.

**One-time setup:** open **Settings → Pages** and set *Source* to **GitHub Actions**.
The workflow's token cannot turn Pages on by itself — creating a Pages site needs
repository admin rights that `GITHUB_TOKEN` does not carry — so until that is set,
the `configure-pages` step fails with `Get Pages site failed` / `Resource not
accessible by integration`. Once it is set, re-run the latest workflow (or push
anything to `main`) and the site publishes to
`https://<owner>.github.io/<repo>/`.

The `GITHUB_PAGES=true` build applies the `/<repo>` base path that project pages
are served under; `REPO_NAME` comes from the workflow, so a rename needs no edit.

### Vercel

The app is a fully static Next.js App Router page, so `vercel` (or `vercel --prod`)
with the defaults is enough — framework detection, build command and output
directory all resolve on their own. Leave `GITHUB_PAGES` unset there: without it
the config is a plain Next app with no base path. Any host that can run
`next build` / `next start` works equally well.

## Analytics

Google Analytics 4 is wired up but off by default — the layout renders no
analytics script at all unless a `NEXT_PUBLIC_GA_ID` build-time env var is set
(a GA4 measurement id, `G-XXXXXXX`), so a local build or a fork never phones
home unless its owner opts in.

- **GitHub Pages:** add a repository variable named `NEXT_PUBLIC_GA_ID` under
  **Settings → Secrets and variables → Actions → Variables** — the workflow
  passes it through to the build. Not a secret: a GA measurement id is public
  in every page's source, so a plain variable is enough.
- **Vercel:** add `NEXT_PUBLIC_GA_ID` under the project's Environment
  Variables.

## Editing the data

`data/models.json` is the single source of truth. Add or correct an entry and the
charts, filters, normalization and recommender all pick it up on the next build —
no other file needs to change.

```jsonc
{
  "id": "some-model",           // stable, used in the shareable ?m= URL
  "name": "Some Model",
  "provider": "Some Lab",
  "released": "2026-05",        // YYYY-MM
  "license": "open",            // "open" | "proprietary"
  "params": 32,                 // billions, or null when undisclosed
  "localTier": "workstation",   // laptop | workstation | server | cluster | null
  "context": 131072,            // tokens
  "maxOutput": 32768,
  "modalities": ["text", "image"],
  "reasoning": true,
  "pricing": { "input": 0.1, "output": 0.3 },   // USD per 1M tokens
  "cutoff": "2024-12",
  "speed": 120,                 // output tokens/sec
  "scores": {                   // null means "not published", never zero
    "mmluPro": 70, "gpqa": 56, "swebench": 30, "aime": 72, "mmmu": null
  },
  "tags": ["open-weights", "self-host"],
  "url": "https://example.com/docs",

  // Open-weight entries only — what it takes to size the model in memory.
  "arch": {
    "layers": 64,
    "kvLayers": 64,          // blocks holding a KV cache; fewer for SSM hybrids
    "kvHeads": 8,            // after GQA grouping; null on MLA
    "headDim": 128,
    "attn": "gqa",           // mha | gqa | mla | hybrid
    "kvLatentDim": null,     // MLA's compressed cache width, when it applies
    "activeParams": null,    // billions per token; null means dense
    "slidingWindow": null,   // local-attention window, when layers interleave
    "globalEvery": null,     // 1 in N layers is full-attention
    "source": "config"       // "config" | "estimated"
  }
}
```

`arch` comes from each model's published `config.json`; where no config exists it
is scaled from the nearest sibling and marked `"estimated"`, which the hardware
page surfaces as `est.` rather than passing off as measured. A hosted model has no
`arch` — nothing is published to size — so it shows as *hosted only* instead of as
a model that does not fit.

`data/hardware.json` is the second catalog: GPUs, Macs and CPU tiers with their
memory, bandwidth and device count. Adding a card is one entry, no code change.

Two derived values are computed from that, never stored:

- **Blended price** — `(3 × input + output) / 4`, a 3:1 input:output token mix.
- **Mean score** — the average of the capability benchmarks a model actually
  publishes, so a missing benchmark lowers coverage rather than scoring zero.

The radar axes for speed, value and context are log-scaled before being normalized
across the catalog, so a 10× lead reads as a step instead of flattening every other
model against the axis.

## About the numbers

The figures are approximate and community-reported, reviewed **September 2026**.
Pricing and benchmark scores move constantly, and list prices ignore batch,
cached-input and volume discounts. Verify against the provider's own documentation
before making a purchasing decision. A blank cell means "not published or not
comparably measured" — it is never a zero.

**Pending re-verification:** `glm-5-3` and `glm-5-3-flash`'s `aaIndex`,
`terminalBench2`, `scicode`, `gpqa` and `mmluPro` scores (added 2026-08-31) each
came from a single, unconfirmed source. Cross-check them against a second source
on the next data review and correct or remove any that don't hold up.

`gpt-6-astra`'s `gpqa`, `frontierMath` and `aaIndex` scores (added 2026-09-04)
are drawn from third-party aggregator summaries rather than OpenAI's own
benchmark page, which the egress proxy blocked on this pass; `frontierMath`'s
range was widened to fit its reported 97.6. Cross-check both against OpenAI's
primary source on the next review. A reported ARC-AGI-3 figure near 100% for
this model was excluded as implausible against the benchmark's near-0%
frontier and the catalog's existing range, rather than recorded unverified.

`qwen3-8-max-0902`'s `osworld`, `swebenchPro`, `gpqa` and `mmluPro` scores
(added 2026-09-09) are carried over unchanged from the prior `qwen3-8-max`
snapshot: Alibaba's own release notes describe this as a coding- and
agentic-focused post-training refresh measured mainly against benchmarks
this catalog doesn't track (TerminalBench 3.0, Code Arena WebDev and
similar), so it isn't confirmed whether the tracked figures actually held
steady or simply weren't re-reported. Cross-check on the next review.
`ling-3-0-flash-sante` (added 2026-09-09) ships with no benchmark scores at
all - InclusionAI hasn't published domain-specific figures for this
health/medicine fine-tune - and is marked `proprietary` rather than
following its `ling-3-0-flash` base's open licence, since no weights are
published for it yet; flip that once (if) they are.

`granite-4-2-3b`, `granite-4-2-8b` and `granite-4-2-30b` (added 2026-09-06,
IBM's August 25 release that the prior two reviews missed) have their
`cutoff` estimated from the catalog's typical release-to-cutoff lag — IBM has
not published one — and `granite-4-2-8b`'s `speed` is interpolated between
the sourced 3B and 30B throughput figures rather than measured directly; the
egress proxy blocked Hugging Face's own model cards. Cross-check all three
against IBM's documentation on the next review.

`deepseek-v4-1-flash` (added 2026-09-10, released the same day) ships with no
benchmark scores: DeepSeek's own comparison table for it emphasizes evals this
catalog doesn't track (CyberGym, DeepSWE v1.1, Automation-Bench), and the two
third-party GPQA Diamond figures found for it - 90.9 and 36.8 - contradict
each other by too wide a margin to record either; the higher one is most
likely a misattribution of sibling `deepseek-v4-flash`'s real 91. Its
`cutoff` is estimated from the catalog's typical release-to-cutoff lag (none
published), `maxOutput` is carried over from the `deepseek-v4-flash` sibling
as a placeholder (not published either), and `speed` is a middle estimate
across community tests that ranged from ~300 to a 427 peak - deepseek.com,
Hugging Face and Artificial Analysis were all blocked by the egress proxy on
this pass. Cross-check all four against a primary source on the next review.

`fugu-max` and `fugu-ultra-v2` (added 2026-09-11, Sakana AI's same-day split
of its Fugu line into a cost-first and a capability-first tier) ship with no
benchmark scores: Sakana's own launch post reports them against a benchmark
suite this catalog doesn't track (GDP.pdf, Chartography, SWEFish, DeepSWE,
AutomationBench, Toolathon, AA-LCR) and only says each model leads on some of
those, without a published score table found for either. The GPQA Diamond
(95.5), SWE-bench Pro (73.7) and Terminal-Bench 2.1 (82.1) figures circulating
for "Fugu Ultra" trace back to the original June 2026 Fugu Ultra v1 release
used as a comparison baseline, not to `fugu-ultra-v2`, so recording them here
would misattribute a superseded model's numbers to the new one. Both models
are Sakana's proprietary router that orchestrates a fixed pool of other
models rather than a single trained network, so `params` and `arch` are
intentionally absent rather than undisclosed-and-missing. `sakana.ai` itself
was blocked by the egress proxy on this pass. Cross-check both against
Sakana's launch post and OpenRouter's model pages on the next review.

`hy4-preview` (Tencent, added 2026-09-12, released 2026-08-28 and missed by
the two prior reviews), `seed-2-1-pro` (ByteDance, added 2026-09-12, released
2026-06-24 alongside the already-catalogued `seed-2-1-turbo`) and `ernie-5-1`
(Baidu, added 2026-09-12, released 2026-05-09) are backfilled gaps rather than
this run's new releases. All three have estimated `cutoff` values (none of
the three vendors published one) and, for `seed-2-1-pro`, an estimated
`speed` — ByteDance's own posts compare it only on evals this catalog doesn't
track (MobileWorld, BrowseComp) and no third-party throughput figure was
found, so it's interpolated below sibling `seed-2-1-turbo`'s measured 41.
`seed-2-1-pro`'s `context` and `maxOutput` are carried over from that same
sibling as placeholders since ByteDance hasn't published architecture details
for the 2.1 generation. `ernie-5-1`'s `params` is left blank rather than
estimated: Baidu discloses it only as a ratio against ERNIE 5.0's own
undisclosed active-parameter count, which doesn't resolve to a number.
`hy4-preview`'s `gpqa` (92.3) and `ernie-5-1`'s `mmluPro` (85.6), `gpqa`
(82.1) and `lmarenaElo` (1476) are the only figures found that map cleanly
onto this catalog's tracked benchmarks; other reported scores for both
(SWE-bench Multilingual, AIME26-with-tools) use evals or conditions this
catalog doesn't track and were left out rather than misattributed.
`huggingface.co`, `seed.bytedance.com` and `ernie.baidu.com` were all
reachable this pass; cross-check all three entries against a second source
on the next review regardless.

`kimi-k2-8-preview` (added 2026-09-14, released 2026-09-11) ships with no
benchmark scores: coverage describes it only as performing "near" its `kimi-k3`
sibling with "significantly more efficient thinking," without a published
score table. Its `context` (1M) and pricing ($0.80 / $3.35) are confirmed
from vendor-facing pricing pages; `params` is left unset rather than guessed,
since sources place it between `kimi-k2-7-code` (1T/32B active) and `kimi-k3`
(2.8T/104B active) without a figure for this checkpoint specifically.
`maxOutput` (65536), `cutoff` (2026-06) and `speed` (55) are all estimates -
`maxOutput` carried over from the `kimi-k3` sibling since K2.8 shares its 1M
context rather than `kimi-k2-7-code`'s 256K, `cutoff` from the catalog's
typical release-to-cutoff lag, and `speed` interpolated between the two
siblings pending a measured figure. `license: open` follows the rest of the
Kimi lineage rather than a confirmed statement for this specific preview.
`llm-stats.com`, `openrouter.ai` and `huggingface.co` were all blocked by the
egress proxy on this pass. Cross-check all of the above against Moonshot's
primary source on the next review.

`ornith-1-5-397b`, `ornith-1-5-35b` and `ornith-1-5-9b` (DeepReinforce, added
2026-09-20, released 2026-08-19 and missed by the two prior reviews) succeed
the catalog's existing Ornith 1.0 line with a self-improving training loop
that generates its own tasks, scaffolds and RL rollouts; MIT-licensed like
their predecessors, with the same 262K native context. `pricing`, `maxOutput`
and `speed` are carried over unchanged from each entry's same-size Ornith 1.0
sibling as placeholders — DeepReinforce has not announced a hosted API price,
output cap or throughput figure for 1.5, and `cutoff` is estimated from the
catalog's typical release-to-cutoff lag. Only `terminalBench2` and `swebench`
are recorded: those were the two figures corroborated across multiple
independent sources for all three sizes, but a circulating GPQA Diamond
figure for the 35B model (89.2, allegedly ahead of a 397B-class model on the
same benchmark) could not be corroborated against a primary source and was
left out rather than risk recording a mixed-up figure. `huggingface.co` and
`ornith.ai` were both blocked by the egress proxy this pass, so every number
above traces through secondary aggregator summaries rather than a primary
source read directly. Cross-check all three against Ornith's own model cards
on the next review.

`mimo-v2-6-pro` and `mimo-v2-6-flash` (Xiaomi, added 2026-09-25, released
2026-09-21/22 and the lab's first entries in this catalog) are two
natively-omnimodal, MIT-licensed MoE checkpoints - Pro at 1.02T total/42B
active, Flash at 309B total/15B active - that debuted as the top-ranked
open-weight models on the Artificial Analysis Intelligence Index (both
score 46 there per multiple independent reports). Only `aaIndex` is
recorded for Pro: a SciCode (60.9) and Humanity's Last Exam (49.4) figure
also circulated but traced back to a single aggregator without a second
source, and Xiaomi's own comparison table otherwise favors evals this
catalog doesn't track (CyberGym, AutomationBench, ProgramBench). Flash
ships with no scores at all for the same reason. `cutoff` (2024-12) is as
published by Xiaomi's own docs and is unusually early relative to the
release date - worth confirming it isn't a copy-paste error on the next
review. Flash's `speed` (375) is estimated by scaling Pro's
Artificial-Analysis-measured 134 tok/s by the two models' active-parameter
ratio, pending a direct measurement. A third variant, `Pro-UltraSpeed`
(a latency-optimized serving config of the same Pro weights, not a
separate checkpoint), and a distilled `MiMo-V2.6-Distill-Qwen-9B` were left
out of the catalog: reported throughput for UltraSpeed ranged from ~125 to
a claimed 20x Pro across sources with no figure corroborated twice, and the
distill's specs weren't confirmed. `huggingface.co`, `artificialanalysis.ai`,
`openrouter.ai` and `mimo.mi.com` were all blocked by the egress proxy this
pass, so every number above traces through secondary aggregator summaries.
Cross-check all of the above against Xiaomi's primary sources on the next
review, and reconsider adding UltraSpeed and the distill once their specs
firm up.

`infix-v1-base` (InfiX, added 2026-12-06, released 2026-12-01 and missed by the
prior reviews) and `yuan-3-0-ultra` (YuanLab.ai, added 2026-12-06, a backfill of
its 2026-03-04 release) both ship with no benchmark scores. InfiX-V1 Base is an
MIT-licensed pretrained (non-chat) MoE checkpoint - 209B total/14B active, 256K
context extendable to 1M - whose only published comparisons are pretraining
evals against other base models; the post-trained `InfiX-V1-preview` its report
describes has no confirmed weights or API yet and was left out. Yuan3.0 Ultra's
published tables cover enterprise evals this catalog doesn't track (RAG,
summarization, Spider/BIRD text-to-SQL). For both, `maxOutput`, `cutoff` and
`speed` are estimates (none published), and neither has an `arch` entry: the
InfiX report gives 40 layers in 10 blocks of three 512-window layers plus one
full-attention layer, but its head counts were not readable, and Yuan's layer
count was not found. Yuan3.0 Ultra's `license: open` rests on the lab's "100%
open source" announcement rather than a licence name read from the model card.
`huggingface.co`, `arxiv.org`, `infix.io` and every release tracker were blocked
by the egress proxy on this pass, so every number traces through search
summaries. Cross-check both against their model cards on the next review. Also
left out this pass: Google's `gemini-4-live` and `gemini-4-live-translate`
(released 2026-12-02; real-time voice models whose base pricing sources
disagree - $3/$12 vs ~$0.75 input) and NVIDIA's Nemotron 4 family (announced
2026-12-01, but Super is slated for early 2027 and no weights were confirmed).

`nemotron-labs-dory-1-0-4b` (NVIDIA, added 2026-12-07, a backfill of its
2026-10-16 release), `apertus-1-5-70b` and `apertus-1-5-8b` (Swiss AI, added
2026-12-07, backfills of their 2026-07-24 release) were all missed by earlier
reviews. Dory is a looped (latent-recurrent) normalized-GPT whose recurrent block
runs 1-4 times per token; its `swebench` (61.8), `gpqa` (72.2) and
`terminalBench2` (22.2, Terminal-Bench 2.1) are NVIDIA's own four-loop figures
from the model card. It has no `arch` entry: secondary sources disagree on its
layer layout (8+20+8 vs 16+40+16) and the config could not be read. Apertus
1.5 is continued pretraining of Apertus 1.0 with image and (experimental) audio
input, a thinking mode and 262K context, under Apache 2.0. Only the 70B's
`mmluPro` (56.4) is recorded; the report's GPQA/AIME table had an ambiguous
thinking-on/off column layout and was left out. Both Apertus `arch` entries are
the 1.0 configs carried over and marked `estimated`. For all three, `maxOutput`,
`cutoff` and `speed` are estimates. `huggingface.co`, `arxiv.org` and every
release tracker were blocked by the egress proxy again, so every number traces
through search summaries; cross-check against the model cards on the next
review. Also seen but left out: BharatGen's Param2-17B-A2.4B (Feb 2026, a
non-commercial early post-training checkpoint) and "abliterated" community
fine-tunes listed by aggregators as December releases.

`gemini-4-live` (Google, added 2026-12-08, released 2026-12-02) was held back on
the 2026-12-06 pass because its pricing looked contradictory ($3/$12 vs ~$0.75
input). The two figures turn out to be different modalities on one price sheet:
text is $0.75 input / $4.50 output (recorded here, as for every other entry),
audio is $3 / $12, and image/video input is $1, with thinking tokens billed as
text output. It is a developer-preview real-time voice model with a single
endpoint and low/medium/high thinking levels; `context` (131,072) and
`maxOutput` (65,536) are from the AI Studio model page and the Gemini 4 Audio
model card. No scores are recorded: Google's headline figure is Tau Voice v2
(79.6, high thinking), which this catalog doesn't track. `cutoff` is an
estimate - two write-ups quote January 2025 from the model card, which is
implausibly early for the Gemini 4 generation and could not be read directly -
and `speed` is a placeholder, since only time-to-first-audio (0.39s) is
published. Its sibling `gemini-4-live-translate` ($3.50 / $21 per 1M audio
tokens) is a speech-to-speech translation model rather than a general LLM and
stays out. Also seen but left out this pass: Google DeepMind's CellGemma E4B
(2026-12-01, an Apache-2.0 single-cell biology model built on Gemma 4 E4B with
a gene-symbol vocabulary and a 16K context, not a general-purpose LLM); a "GLM
5.3 Flash Cybersecurity (HeimdaLLM)" listing dated 2026-12-08 that appears on a
single aggregator only and in nothing from Z.ai; IBM's Granite Docling V2
(document conversion) and Cohere's Transcribe 2 (speech recognition); and Grok
4.8, which is still in limited testing with no API model ID, price or context
published. Every primary source (deepmind.google, ai.google.dev) and release
tracker was blocked by the egress proxy again, so all of the above traces
through search summaries.

`muse-ember-1-1` (Meta, added 2026-12-10, released 2026-12-08), `solar-mini-4-5`
(Upstage, added 2026-12-10, a backfill of its 2026-12-03 general release) and
`nanbeige4-3-3b` (Nanbeige, added 2026-12-10, open weights released 2026-12-09).
Muse Ember 1.1 is a refresh of `muse-ember-1-0` about 30% cheaper per token
($0.07 / $0.35); its `aaIndex` (41) is Artificial Analysis's figure, five points
above 1.0's 36 on the same scale. Artificial Analysis also lists Terminal-Bench
4.1 and HLE-Diamond figures, which this catalog doesn't track. `context` and
`maxOutput` are OpenRouter's listing (a 944K output figure elsewhere traces to
1.0 pages), `speed` (220) is OpenRouter/ModelGrep throughput, not a Meta figure,
and `modalities` and `cutoff` are carried over from 1.0. Solar Mini 4.5 is an
API-only MoE (34B total / ~3B active, 512K context) whose weights are not
public, so it is `proprietary` with no `arch`. `pricing` is the $0.10 / $0.40
list price; a 90% launch discount runs to 2026-12-15. No scores are recorded:
Upstage quotes an Artificial Analysis index of 24.45, but no AA page confirms
it or which index version it is on. `maxOutput` (128K) comes from a single
aggregator, and `cutoff` and `speed` are estimates. Its predecessor Solar Mini
4 (2026-09-30) is still not catalogued. Nanbeige4.3-3B is an Apache-2.0 looped
transformer (4.17B total, 3B non-embedding) distilled from Nanbeige4.3-33B,
with a 512K context. Only the model card's `gpqa` (89.4, self-reported) is
recorded. Artificial Analysis scores it 15, the top open-weights model under
20B, but that is on Intelligence Index v5, not the v4.1 this catalog tracks.
Its `maxOutput`, `cutoff` and `speed` are estimates. It has no `arch` entry
because the loop layout could not be read. Also seen but left out: Weight Space
Labs' Theta (2026-12-08, a model trained on other models' weights rather than a
general LLM); Moonshot's "Kimi K3.1 Pro Cyber", which appears on one aggregator
only; and Grok 4.8, which still has no API release. `huggingface.co`,
`artificialanalysis.ai`, `dev.meta.ai`, `console.upstage.ai` and every release
tracker were blocked by the egress proxy, so all of the above traces through
search summaries.

`command-a-plus` (Cohere, added 2026-12-11, a backfill of its 2026-05-20
open-weights release) and `gemma-4-12b` (Google, added 2026-12-11, a backfill
of its 2026-06-03 release) were both missed by earlier reviews. Command A+ is
an Apache-2.0 MoE (218B total / 25B active) and Cohere's first multimodal
reasoning model, with a 128K input context and 64K output per Cohere's
changelog (OpenRouter lists 192K). `pricing` is the $0.30 / $1.50 rate that
OpenRouter and most aggregators show; one aggregator says Cohere bills it at the
Command A tier ($2.50 / $10). `gpqa` (76.1) and `hle` (12.0) are Artificial
Analysis figures relayed by OpenRouter. No `aaIndex` is recorded because the
sources disagree (6 vs 29-37) and neither names the index version. `cutoff`
and `speed` are estimates. Gemma 4 12B is a dense, encoder-free Apache-2.0
model that takes text, image and audio input with a 256K context. Its `gpqa`
(78.8), `aime` (77.5, AIME 2026 no tools), `livecodebench` (72.0, v6) and
`mmluPro` (77.2) are Google's model-card figures. One third-party table gives
its GPQA as 58.6, but that is the E4B figure. `pricing` is 0 because no hosted
list price was found. `maxOutput` and `cutoff` follow the other Gemma 4 entries,
and `speed` is an estimate. Neither has an `arch` entry. Also checked but left out this pass: Google's
`gemini-transcribe-1` (2026-12-10, speech recognition) and Nano Banana 3
(2026-12-08, image generation); Thinking Machines' Inkling 2 Small, whose
2026-12-11 gateway listing is the already catalogued November model; and Grok
4.8, which still has no API release. `huggingface.co`, `cohere.com` and every
release tracker were blocked by the egress proxy, so all of the above traces
through search summaries.

`gpt-6-3-astra` (OpenAI, added 2026-12-12, released 2026-12-11) is the
successor to GPT-6.2 Astra. It is available in ChatGPT, Codex and the API as
`gpt-6.3-astra`, and it is the first Astra model with native audio and video
perception. `pricing` stays at $8 / $40, the same as GPT-6.2 Astra. Prompts
over 272K input tokens are billed at $16 / $60, which the flat field does not
capture. `context` (1.05M total, 922K max input) and `maxOutput` (128K) come
from aggregator listings. `gpqa` (96.6) comes from a single aggregator and has
not been checked against OpenAI's launch table. `cutoff` and `speed` carry
over GPT-6.2 Astra's values as estimates. Also checked this pass, and nothing
new was found: Moonshot's Kimi K3.1 Pro Cyber and Google's Nano Banana 3 and
`gemini-transcribe-1` were already reviewed and left out. `llmgateway.io`
and `flaviocopes.com` were blocked by the egress proxy, so this entry traces
through search summaries.

`inkling-2-mini-base` (Thinking Machines, added 2026-12-13, released
2026-12-11) and `subq-savant-1-4` (Subquadratic, added 2026-12-13, a backfill
of its 2026-12-02 public launch, missed by earlier runs). Inkling 2 Mini Base
is the Apache-2.0 pretrained checkpoint behind `inkling-2-mini` (26.4B total,
5.4B active with looping), with text and image input and a 512K training
context. It has no chat template, post-training or reasoning, and is meant for
research and fine-tuning. No scores are recorded. `maxOutput` follows the
instruct model, and `cutoff` and `speed` are carried over from it as
estimates. SubQ Savant 1.4 is the first catalogued model from Subquadratic, a
new provider. It is an API-only reasoning model on Subquadratic Sparse
Attention, with a 4M-token (4,194,304) window shared by input and output, and
it takes image and PDF input. `pricing` is the $0.10 / $0.50 list rate (cached
input $0.01); one listing says it was free during the December preview.
`gpqa` (92.4) is vendor-reported from Subquadratic's own harness and has not
been reproduced. Its headline RULER (92.6 at 4M) and AA-LCR (84.5) figures are
on evals this catalog doesn't track. `cutoff` (not stated) and `speed` are
estimates. Time to first token is about 10s at 1M and 45s at 4M tokens.
Neither has an `arch` entry. Also seen but left out this pass: OpenThai 2.1
Bolt 74B-A9B and OpenThai 2.2 (iApp's Thai fine-tunes of Nemotron 3.5 Bolt and
Qwen4-35B-A3B); Nemotron 3.5 Bolt 74B-A9B itself, which is still to be
verified for a later pass; decision models that generate no text (Nace's Drex
Max v2, Morph's Prism, SubQ Snap 1.3, Cloudflare's Clef 2); speech, image and
video models (Inworld TTS-2, Fish Audio S3 Pro, HappyWan); OpenCode's stealth
"Tinsel Alpha"; and more abliterated or uncensored community fine-tunes.
Specs come from the models.dev registry on GitHub, which cites the vendor
pages. `huggingface.co`, `openrouter.ai`, `models.dev` and the release trackers
were blocked by the egress proxy, so nothing was checked against a primary page.

`deepseek-v4-1-flash-1214` (DeepSeek, added 2026-12-14, released 2026-12-14)
is the December update of DeepSeek V4.1 Flash, MIT-licensed with weights on
Hugging Face. It adds parallel tool calls and better long-horizon computer use.
The API alias `deepseek-flash`, and the retired `deepseek-v4-flash` names, now
route to it. `pricing` stays at the existing Flash rate carried by
`deepseek-v4-1-flash-1017`. `params`, `context`, `maxOutput`, `cutoff` and
`speed` are also carried over from 1017, so `cutoff` and `speed` remain
estimates. No scores are recorded. The model card's figures (Terminal-Bench
4.1 at 61.1, Terminal-Bench Science 0.1 at 46.5, OSWorld 2.1 at 83.3,
SWE-sweep, THU-ResearchMath) are on versions or evals this catalog doesn't
track. One aggregator lists a $0.018 input rate, which looks like a cache-hit
price, so it was not used. It has no `arch` entry, the same as 1017. Also seen
but left out this pass: MiniMax-M4-Highspeed (2026-12-14), a faster serving
tier of `minimax-m4` with the same model and performance; healthcare
configurations of GPT-6.3 Astra, GPT-6.1 Terra and GPT-6 Luna; Venice's
abliterated Kimi K3.1 Pro; Kling 4.0 video and image models; and Nemotron 3.5
Bolt 74B-A9B, which is still unverified. `api-docs.deepseek.com` and
`openrouter.ai` were blocked by the egress proxy, so specs come from the
models.dev registry on GitHub and search summaries of DeepSeek's release note.

`seed-2-2-turbo` (ByteDance), `fugu-max-v2` (Sakana AI), `mai-thinking-1`
(Microsoft) and `grok-4-3` (xAI) were added 2026-12-15. Seed 2.2 Turbo
(released 2026-12-15, API ID `doubao-seed-2-2-turbo-261215`) adds audio input
to text, image and video, with a 1,048,576-token window and 262,144 output.
`pricing` is Volcengine Ark's CNY 3 / 15 list rate converted at 6.70, since no
BytePlus USD rate is listed yet. No scores are recorded, and `cutoff` and
`speed` are estimates. Press coverage so far only describes a "Seed 2.2
Preview" in the Doubao app, so the specs rest on the registry's reading of
Ark's model list and release note. Fugu Max v2 (released 2026-12-15) is
Sakana's orchestration model and the default in its open-source Sakana Code
agent. `pricing` is the $1 / $4.50 list rate (cached input $0.10), down from
$2 / $6 on `fugu-max`, whose API alias now routes to v2. `maxOutput` is the
1M shared limit Sakana's API lists. No scores are recorded: its Terminal-Bench
4.0 (72.2), DeepSWE (85.0) and SWE-Atlas figures are on evals not tracked
here, and its τ³-Banking figure (52.9) sits well above the published
leaderboard range this catalog uses, so it was left out rather than mixed in.
`cutoff` and `speed` are carried over from `fugu-max` as estimates.
MAI-Thinking-1 is a missed entry: Microsoft AI's first reasoning model, in
public preview on Foundry since 2026-08-12. It is a sparse MoE with 35B active
and about 1T total parameters, but it is hosted-only, so `params` stays null.
It is text-only, with a 256K token budget and 64K output, and `pricing` is the
$2 / $8 Foundry rate. `swebench` (73.5), `swebenchPro` (52.8) and `aime` (97.0,
AIME 2025; 94.5 on AIME 2026) are Microsoft-reported figures read from
secondary trackers. Its Terminal-Bench 2.0 score (46) is on the older revision
and is not recorded. `cutoff` (not published) and `speed` are estimates. Grok
4.3 is also a missed entry, released 2026-04-17 and still served by xAI and
Azure: 1M context, 30K output, $1.25 / $2.50 (double past 200K prompt tokens).
No scores are recorded, because its Artificial Analysis figures (Intelligence
Index 53, GDPval-AA 1500) are on the versions before the ones tracked here.
`cutoff` and `speed` are estimates. Also seen but left out this pass:
QuiverAI's Arrow 2.5 and Arrow 2.5 Telos (SVG generation models); GLM-5.2 Fast
Preview (a host speed tier of `glm-5-2`); OrcaCyber Flash 1214 (a reseller
build of `deepseek-v4-1-flash-1214`); Perplexity's pplx-decider-v1.3 and other
decision models; Lyria 4, Gemini Transcribe 1 and Gemini Robotics ER 2
Streaming; NVIDIA's Kumo-Labs TLP tabular model; and Nemotron 3.5 Bolt
74B-A9B, which is still unverified. Specs come from the models.dev registry on
GitHub plus web search summaries; no vendor page was opened directly.

`bienenelfe-mini` (Aleph Alpha) and `zaya1-5-8b-diffusion` (Zyphra) were added
2026-12-16. Both are backfills that earlier runs missed, and nothing new was
found dated 2026-12-16 itself. Bienenelfe-Mini (released 2026-12-12) is an
Apache-2.0 English-German reasoning MoE with 11.9B total and 0.65B active
parameters across 50 layers (384 routed experts plus one shared, 6 routed per
token). Aleph Alpha calls it a research model, built as an internal proxy for
its Bienenelfe 1.0 and 1.1 training recipes, and advises against production
use. There is no hosted API, so `pricing` is zero. `context` is the 262,144
native window most coverage gives; one write-up instead reports 16,384-token
pre-training with a 1,048,576 maximum by extrapolation. No scores are
recorded: its 65.5 overall is on Aleph Alpha's own suite, its AIME figure
(86.9) is AIME 2026 rather than the 2025 set tracked here, and the search
summary of its GPQA Diamond row (73.9 and 78.0 against Qwen3.5 4B) did not
say which figure belongs to which model. `maxOutput`, `cutoff` and `speed` are
estimates. ZAYA1.5-8B-Diffusion (released 2026-12-10; one source says
2026-12-11) is the first catalogued model from Zyphra, a new provider. It is
an Apache-2.0, text-only coding MoE with a selectable thinking mode that
drafts several tokens per pass with diffusion heads and verifies them itself,
which Zyphra reports as 1.7-2.1x faster than autoregressive decoding of the
same weights. `params` is the 9.5B checkpoint: an 8.8B backbone (1.3B active,
40 layers, 16 experts per layer) plus 0.67B of draft heads. `swebench` (61.1)
is Zyphra-reported and not reproduced. Its SWE-bench Pro v2 (58.3), AA-LCR
(57.7) and 16-eval average (49.5) are on versions or evals not tracked here.
`context` (131,072) is carried from ZAYA1-8B via secondary listings, and
`maxOutput`, `cutoff` and `speed` are estimates. The fast path needed Zyphra's
own vLLM image at launch. There is no hosted API, so `pricing` is zero.
Neither has an `arch` entry. Also seen but left out this pass: MagicPath's
Juice 1 (a design model that returns one HTML page); ScaleDown's Toolcall Fast
(a constrained-decoding tool-call model); decision models (LangChain's Raven
1, Liquid's d1.3, Gemini Decision 2, Nemotron 3.5 Decision 8B, REAX 1.5);
Kling 4.5 Preview and Lyria 4; MiniMax-M4-Highspeed (a serving tier of
`minimax-m4`); and Nemotron 3.5 Bolt 74B-A9B, which is still unverified. The
registry check used the models.dev repository on GitHub. `aleph-alpha.com`,
`huggingface.co` and the release trackers were blocked by the egress proxy, so
both entries rest on web search summaries of secondary coverage, and no
vendor page or model card was opened directly.

`mistral-5-flash` and `mistral-5-nano` (Mistral), `sensenova-6-9-flash`
(SenseTime), `gemini-live-1` (Google), `nemotron-3-ultra-550b` (NVIDIA) and
`glimpse-1-0` (Elorian Labs) were added 2026-12-17. Mistral 5 Flash and Mistral
5 Nano (both released 2026-12-17) are open-weight preview MoEs with text and
image input and a 1,048,576-token window: Flash is 422.1B total / 24.1B active,
Nano 95.2B total / 6.7B active (one H100, per Mistral). The weights sit on
Hugging Face under the NemoChonk repo names, licensed under Mistral's "5
Ecosystem Open-Weight License", a modified MIT that asks organizations above
$1B annual revenue for a separate agreement; `license` is `open` on that
basis. `pricing` is Mistral's list rate ($0.21 / $0.60 for Flash, $0.105 /
$0.30 for Nano); the half-price figures some listings show are OpenRouter's
introductory discount. `maxOutput` (262,144) is the cap on OpenRouter's
Mistral-served endpoint, since Mistral publishes none. No scores are recorded:
the model card's Artificial Analysis Intelligence Index figures (40.4 and
35.7) sit in a table that gives GLM-5.3 31.3 against the 60 recorded here, so
they are on a different index version, and its Terminal-Bench 4.1, Coding
Agent Index, CritPt and HLE-Diamond rows are not tracked. `cutoff` (not
published) and `speed` are estimates. SenseNova 6.9 Flash (released
2026-12-14, missed) is the first catalogued model from SenseTime, a new
provider: hosted-only, text and image input, 1,048,576 context and 393,216
output per the host's model list. `pricing` is the $0.15 / $0.60 SenseTime
quotes in its English announcement (CNY 1 / 4 in the Chinese one). Its
benchmark claims (DeepSWE, AutomationBench, WorkBuddyBench) are SenseTime's
own on evals not tracked here, so no scores are recorded; `cutoff` and `speed`
are estimates. Gemini Live 1 (generally available 2026-12-16) is the
production realtime speech-to-speech model in the Live API, catalogued the
same way as `gemini-4-live`: 131,072 input / 65,536 output tokens and the
text rate of $0.75 / $4.50 as `pricing` (audio is $3 / $12). No scores are
recorded, and `cutoff` and `speed` are carried over from `gemini-4-live` as
estimates. Nemotron 3 Ultra 550B is a missed entry, released 2026-06-04:
NVIDIA's largest open-weight Nemotron 3, a 550B MoE with 55B active, text-only,
1M context and 128K output. Its scores are NVIDIA-reported from the model
card: `swebench` 70.7, `terminalBench2` 56.4 (Terminal-Bench 2.1),
`livecodebench` 89.0 (v6), `gpqa` 87.0, `hle` 26.7 (no tools) and `mmluPro`
86.8. Its GDPval figure (46.7% wins or ties) is not on the Elo scale used
here and is left out. `pricing` is the $0.30 / $1.20 OpenRouter lists; Baseten
charges $0.60 / $2.40. `cutoff` is the published pre-training cutoff, and
`speed` is an estimate. Glimpse 1.0 is also a missed entry, released
2026-10-16 and the first catalogued model from Elorian Labs, a new provider:
a hosted research-preview visual reasoning model over images and video,
post-trained on an unnamed open-weights base, with no weights released.
`context` (262,144) is Together's limit, `maxOutput` (256,000) is OpenRouter's
listing, and `pricing` is the $0.60 / $3 Together rate. No scores are
recorded, and `cutoff` and `speed` are estimates. None of the six has an
`arch` entry. Also seen but left out this pass: Gemini Live Duplex 1 (billed
per session minute, and reported by one source only); Gemini Titanium, a
restricted cyber-defense model reported by a single page; TypeSafe's Jev 1.16
and LangChain's Raven 1 (decision models with no generated text); Muse Image
2.0, Muse Video 2.0, MAI-Image-2.7 and QuiverAI's Arrow 2 models (image, video
and SVG generation); Qwen3.7 Plus and Max (older hosted tiers); PRATHAM, an
Indian Army model with no public specs; and Nemotron 3.5 Bolt 74B-A9B, which
is still unverified. Specs come from the models.dev registry on GitHub plus
web search summaries; no vendor page or model card was opened directly.

`gemini-helium` (Google), `coze-2-2-turbo` (ByteDance), `smaug-flash`
(Abacus.AI), `whittle-9b` (Literal Labs) and `visionpsy2-850m` (Tether) were
added 2026-12-18. Gemini Helium (GA 2026-12-18) succeeds Gemini 4 Hydrogen as
Google's fast, high-volume model: text, image, audio, video and PDF in, text
out, 1,048,576 context, 65,536 output per request, five thinking levels, and
the same $1.50 / $7.50 list price as Hydrogen. No scores are recorded: Google's
chart reports Terminal-Bench 4.1, HLE-Diamond, AutomationBench, Code Arena
WebDev and an Artificial Analysis Index on v5.1, none of which match the
versions tracked here. `cutoff` (not published) and `speed` are carried over
from `gemini-4-hydrogen` as estimates. Coze 2.2 Turbo (announced 2026-12-16 at
Volcengine FORCE, missed) is the first Coze-series model, hosted on Ark:
1,048,576 context, 262,144 output, text/image/audio/video in; `pricing` is the
CNY 3 / 15 list rate converted at 6.713 per USD, and `cutoff` and `speed` are
carried over from `seed-2-2-turbo` as estimates. Smaug Flash (released
2026-09-10, missed) is Abacus.AI's MIT-licensed agentic-coding fine-tune of
DeepSeek-V4-Flash-0731; `params` (284) and the `arch` entry (`estimated`) are
the base model's, since a third-party listing's 304B could not be checked
against the card. `maxOutput` is the card's 384K recommendation and `pricing`
is Abacus.AI's $0.10 / $0.40. Its DeepSWE, AutomationBench, NL2Repo and
LiveBench figures are not tracked here. Whittle 9B (released 2026-12-01,
missed) is a ternary-weight build of Qwen3.5-9B with an optional vision tower,
262,144 context and 81,920 output; it is gated under the Literal Labs
Non-Production Licence, so it carries the `non-commercial` tag. VisionPsy2-850M
(released 2026-12-03, missed) is Tether's Apache-2.0 on-device VLM fine-tuned
from Qwen3.5-0.8B, non-thinking, 131,072 context. Both are local-only (`pricing`
0 / 0), and their `arch` entries are scaled from the Qwen3.5 hybrid layout and
marked `estimated`; `cutoff` and `speed` are estimates. Held back this pass:
Meituan's LongCat-2.6-Flash-Preview (2026-12-18; no per-token price published
yet), Nex AGI's Nex-IC (a chip-design fine-tune whose modalities and base
conflict between sources). Left out: GPT-Live 1.2 and StepAudio 3 Chat
(realtime/speech models with no published token limits), Seedance 2.6 (video
generation), and GLM 5.3 Flash Cybersecurity (a reseller fine-tune).
`blog.google` and `huggingface.co` were blocked by the egress proxy, so specs
come from the models.dev registry on GitHub plus web search summaries.

`muse-glimmer-1-5` (Meta), `affine-i-9b` (Affine) and `orion-plus-27-1`
(Substrate AI) were added 2026-12-19. Muse Glimmer 1.5 (released 2026-12-18)
is Meta's Apache-2.0, ~29.6B dense open-weight multimodal model distilled from
Muse Wonder: text, image and video in, 1,048,576 context, reasoning effort up
to xhigh, cutoff 2026-02. Meta publishes no separate output cap, so `maxOutput`
equals the context, as in the registry. `pricing` is the $0.30 / $1.20 charged
by OpenRouter, Vercel AI Gateway, Kilo and NanoGPT (Meta does not host it).
No scores are recorded: the card reports MMMU-Pro, OSWorld 2.1, Terminal-Bench
4.1, HLE-Diamond, DeepSWE and an Artificial Analysis Index v5.0.2, none of which
match the versions tracked here. Its `arch` entry is copied from
`muse-glimmer-30b` and marked `estimated`; `speed` is an estimate.
Affine-I-9B (released 2026-12-18) is an MIT-licensed 9B reasoning model trained
by Bittensor Subnet 120 miners from MiMo-V2.6-Distill-Qwen-9B (a Qwen3.5-9B
SFT): 262,144 context, 81,920 output (the card's largest recommended budget),
vision encoder retained. Its SWE-bench Verified 70.1, Terminal-Bench 2.1 60.2,
GPQA Diamond 81.4 and AIME 2026 90.8 are vendor-reported and unusually high for
its size. `pricing` is Chutes' $0.03 / $0.12; `cutoff`, `speed` and the `arch`
entry (Qwen3.5-9B layout, `estimated`) are estimates. Orion Plus 27.1 (preview
2026-12-09, GA 2026-12-18) is Substrate AI's proprietary Orion chat and vision
model served on its Serenity Edge platform: 1,048,576 context, 32,768 output,
reasoning levels none to xhigh. `pricing` is Cortecs' EUR 0.051 / 0.31 list
rate converted at 1.0704 USD per EUR; no cutoff is published, so `cutoff` and
`speed` are estimates. Held back this pass: Prime Intellect's INTELLECT-4
(2026-12-19; on OpenRouter at $0.10 / $0.40 with 1M context, but parameters,
licence and base model could not be confirmed) and LongCat-2.6-Flash-Preview
(still no per-token price). Left out: Xiaomi's MiMo-V2.6-Pro-MOPD and
MiMo-V2.6-Flash-MOPD (post-training checkpoint revisions of the existing
`mimo-v2-6-pro` and `mimo-v2-6-flash` entries) and TypeSafe's Jev 1.16 (a
decision model with no generated text). `research.meta.ai`, `huggingface.co`
and `primeintellect.ai` were blocked by the egress proxy, so specs come from
the models.dev registry on GitHub plus web search summaries.

`intellect-4` (Prime Intellect) was added 2026-12-20. INTELLECT-4 (released
2026-12-18) is an MIT-licensed 284B-total / 13B-active MoE post-trained from
DeepSeek-V4-Flash-Base as a recursive language model: text only, 1,048,576
context, 131,072 output on Prime Intellect's own serving, reasoning always on
(effort low, high or max). `pricing` is the $0.10 / $0.40 charged by Prime
Intellect through the Hugging Face router, OpenRouter, Kilo and NanoGPT. The one
score recorded is the vendor-reported Terminal-Bench 2.1 of 81.0 (Prime Agent
harness, max effort). Its EnterpriseOps-Gym 45.0 is left out because it was not
measured on the Artificial Analysis leaderboard tracked here. The card's DeepSWE,
HLE-Diamond, APEX-Agents and other results are left out for the same reason:
the versions don't match. No cutoff is published, so `cutoff` and `speed` are
estimates. Its `arch` entry copies `deepseek-v4-flash` with 13B active, marked
`estimated`. Held back again: LongCat-2.6-Flash-Preview (still no per-token
price). Left out: LangChain's Raven 1 (a decision model), Gemini 4 Live
Translate (audio-only realtime), and older OCR, embedding and specialist
checkpoints that newly turned up on hosts (LightOnOCR 3 4B, Harrier OSS v1,
MechVL 4B RL). `huggingface.co` and `primeintellect.ai` were blocked by the
egress proxy, so specs come from the models.dev registry on GitHub.

## Design notes

- Up to ten models can be compared at once, which is more than any palette can name.
  Categorical colors come from a CVD-validated palette, ordered so the first six
  selections take its most separated slots; past eight the hues repeat outright. So
  identity never rests on hue: every series carries a **number**, drawn as a badge on
  the mark and repeated in the legend, the selection tray and the table header. Radar
  strokes add a dash pattern, bars label their ends with the badge, and scatter points
  keep their names while few enough are labeled to fit.
- Each chart legend is also a visibility control: click a chip to hide that series
  everywhere on the page, shift-click to isolate it. Hidden state is carried by a
  strike-through and a hollow mark as well as by opacity, rides along in the share
  link as `?hide=`, and never touches the spec table — a data table stays complete.
  A hidden model on the scatter rejoins the anonymous cloud rather than vanishing.
- Color outside the charts is an identity layer, never decoration for its own sake.
  Each provider draws a stable hue from the same eight-slot palette (hashed from the
  name, so a provider keeps its color as the catalog grows), licence has its own two
  hues — aqua for open weights, violet for proprietary — and the nav rail gives each
  section a hue so the sidebar reads as a map. Every dot and badge sits beside the
  text it labels, so nothing rests on hue alone.
- The cost-vs-capability cloud is split by licence in those same two hues. They clear
  the all-pairs CVD and normal-vision gates in both modes; the cloud sits at partial
  opacity so the labeled selection still reads on top of it.
- Fit state on `/hardware` is a four-way encoding — fits, tight, too big, hosted-only — and
  every cell carries a glyph and a screen-reader label as well as a status hue, so the
  quantization ladder survives greyscale and CVD. "Too big" is drawn hollow on the scatter as
  well as dim. Hosted models are labelled *hosted only*, never *won't fit*: they are not too
  large, they are undownloadable, and the distinction is the reader's whole question.
- Readability: table text at 15px with zebra striping, a sticky header and a hover
  wash; the mean and SWE-bench columns carry a length bar under the number; light-mode
  muted ink is stepped down from the palette default to clear 4.5:1 on the page plane;
  and focus-visible draws one accent ring everywhere.
- Dark is the default theme; the toggle persists to `localStorage` and is stamped
  before first paint so the page never flashes.
- The selection lives in the URL (`?m=claude-opus-5,gpt-5`), so any comparison is
  shareable. Order matters: it assigns the colors and badge numbers, and the tray's
  arrows reorder it.
- Charts grow rather than shrink. Benchmark bars run as columns or rows, at three bar
  sizes, and the plot scrolls inside its container while the 0-100 axis is drawn a
  second time in a pinned strip outside the scroller, so the scale is still there once
  you have scrolled away from it. A brush windows the benchmark axis. The radar drops
  its fills above four series so ten outlines stay traceable.
- Wide tables scroll inside their own containers, with the spec column pinned; the page
  body never scrolls sideways.

## Layout

```
app/                 one directory per route, plus design tokens and the root layout
app/models/[id]/     statically generated model pages (generateStaticParams)
components/          app shell, browser, recommender, spec table, selection tray
components/charts/   radar, cost-vs-capability scatter, benchmark bars
lib/                 typed catalog, derived metrics, selection state, scoring
lib/hardware.ts      memory and throughput model — pure functions, no React
lib/coverage.ts      what is measured and what is missing — pure functions, no React
data/models.json     the catalog
data/hardware.json   GPUs, Macs and CPU tiers: memory, bandwidth, device count
```
