# LLM API Pricing Comparison: Real per-Million-Token Rates for GPT, Claude, Gemini, DeepSeek and the Open Models — Plus the Levers That Cut a Real Bill

Every number below comes from the provider's own pricing page, confirmed on December 22, 2026, and normalized to US dollars per million tokens. I've kept list prices separate from the modifiers that change them — prompt caching, batch discounts, peak and off-peak windows, long-context surcharges — because those modifiers decide real invoices far more than headline rates do.

The back half answers a question most comparison tables skip: whether an API gateway that charges provider list price plus a small routing fee is worth it over calling providers directly. If you already know you want a gateway and just need the plans, they're all on one page: 👉 [Vynaris plans and API keys](https://vynaris.com/pricing?via=i7m8f9h4). Everyone else, the raw comparison comes first.

## Prices per million tokens, side by side

| Provider | Model | Input /1M | Output /1M | Cached input /1M |
| --- | --- | --- | --- | --- |
| OpenAI | GPT-6 Astra | $10.00 | $50.00 | $1.00 |
| OpenAI | GPT-6.1 Sol | $2.00 | $10.00 | $0.10 |
| OpenAI | GPT-6.1 Terra | $1.00 | $5.00 | $0.05 |
| OpenAI | GPT-6 Luna | $0.10 | $0.50 | $0.01 |
| Anthropic | Claude Fable 5.2 | $8.00 | $40.00 | $0.20 |
| Anthropic | Claude Opus 5.5 | $4.00 | $20.00 | $0.20 |
| Anthropic | Claude Sonnet 5.5 | $2.00 | $10.00 | $0.10 |
| Anthropic | Claude Haiku 5.5 | $0.10 | $0.50 | $0.01 |
| Google | Gemini 4 Argon | $4.00 | $20.00 | $0.20 |
| Google | Gemini 3.1 Pro | $2.00 | $12.00 | $0.20 |
| Google | Gemini 3.8 Flash | $0.75 | $3.75 | $0.075 |
| Google | Gemini 3.5 Flash-Lite | $0.30 | $2.50 | $0.03 |
| xAI | Grok 4.7 | $2.00 | $6.00 | $0.50 |
| Mistral | Mistral Large 4 | $0.70 | $2.10 | $0.07 |
| Moonshot AI | Kimi K3.1 Pro (open) | $2.00 | $10.00 | $0.20 |
| Alibaba | Qwen3.8-Max (open) | $2.00 | $6.00 | $0.25 |
| Z.ai | GLM 5.3 (open) | $1.40 | $4.40 | $0.26 |
| DeepSeek | DeepSeek V4.1 Flash (open) | $0.30 peak | $1.20 peak | $0.003–$0.006 |
| MiniMax | MiniMax M3.1 Flash (open) | $0.15 | $0.60 | $0.015 |
| Cohere | Command R7B | $0.0375 | $0.15 | — |
| Amazon Bedrock | Nova Micro | $0.035 | $0.14 | — |
| DeepInfra | Llama-3.1-8B-Instruct-Turbo | $0.02 | $0.04 | — |

Details that change these numbers:

- **Gemini 4 Argon's** introductory $2/$10 rate expired on November 30, 2026; the $4/$20 above applies from December 1. Gemini 3.5 Flash-Lite's output price already includes thinking tokens.
- **DeepSeek's** row shows weekday peak rates (01:00–04:00 and 06:00–10:00 UTC, excluding Chinese public holidays). Every other hour is billed at half: $0.15 input, $0.60 output. Cache-hit input drops to $0.003 off-peak and $0.006 peak.
- **Grok 4.7's** rates hold for prompts under 200,000 tokens. From 200,000 they double to $4 input and $12 output, with cached input at $1. The model accepts up to 500,000 tokens of context.
- **Haiku 5.5's** rates apply to prompts up to 100,000 tokens; past that, $0.50 input and $2.50 output.
- **Anthropic** does it differently: Claude 4.6 and later bill one per-token rate across the full 1M context window, so a 900k-token request costs the same per token as a 9k one.
- Open-weight models are shown at their makers' own API prices. Third-party hosts charge differently — more on that below.
- A dash means the provider doesn't publish a cached-input price.

## The cheapest option depends on what "cheap" has to buy

By raw list price among the models above, GPT-6 Luna wins at $0.10/$0.50, and MiniMax M3.1 Flash is the cheapest open model on its maker's own API at $0.15/$0.60. Those numbers get you real work done — sorting, extraction, short answers — but they aren't frontier models.

When cheap also has to mean capable, two picks come up repeatedly. DeepSeek's flash tier at $0.30/$1.20 is the value anchor among open models, and GPT-6.1 Terra at $1/$5 is the least expensive OpenAI card that behaves like a frontier model. GLM 5.3 sits between them at $1.40/$4.40.

Then there's the third-party host market, where open weights get resold at wildly different rates. Independent trackers covering hundreds of providers have listed GLM-5.3-Flash output as low as $0.0185 per million tokens and DeepSeek V4.1 Flash input at $0.005, and one measured a 14,516× price spread for a single model across hosts. Before you chase the floor: each host runs its own serving stack, so quantization, context limits, rate limits, and uptime all differ. The cheapest listing is a lead, not a decision. Test on your own workload before moving production traffic.

## What actually moves the bill

**Output costs more than input — but by an unpredictable amount.** A model reads your prompt in one parallel pass and writes its answer one token at a time, so providers price generation higher. The ratio isn't fixed, though. Grok 4.7 and Mistral Large 4 charge 3× for output. Gemini 3.5 Flash-Lite charges more than 8×. Some models price the two identically. Any rule of thumb like "output always costs 3–5× more" will misprice your workload.

**Caching is the biggest quiet discount.** When your prompt starts with text you send every time — a system prompt, a fixed document — the provider can cache it and bill it at a steeply reduced rate. On Claude Sonnet 5.5 and GPT-6.1 Sol, cached input costs 95% less than fresh input. A concrete request to GPT-6.1 Sol with 3,000 input tokens and 500 output tokens costs $0.0110. If 2,000 of those input tokens are a cached system prompt, the same request costs $0.0072 — a third off, from arranging your prompt correctly. Put unchanging content first; cached rates only apply to the prefix.

**Batch halves everything — if you can wait.** Anthropic, OpenAI, and Google all charge 50% less for asynchronous batch requests. DeepSeek's off-peak window does the same thing for jobs you can schedule outside weekday peak hours.

**Long prompts can jump tiers.** Grok 4.7 doubles at 200,000 prompt tokens; Haiku 5.5 quintuples at 100,000. A model's maximum context length tells you what fits, not what it costs — check whether your rates survive your longest prompts.

**The tokenizer trap.** Anthropic states that Claude 4.7 and later produce roughly 30% more tokens for the same text than Sonnet 4.6 and earlier. Moving from Opus 5 to Opus 5.5 doesn't change tokenizers; moving up from something like Opus 4.1 does. Measure token counts on your own prompts before comparing a new generation against an old bill.

**Model versions are separate rate cards.** The newest Astra generation lists at $8/$40; the earlier GPT-6 Astra is $10/$50; GPT-6.1 Sol is $2/$10. A family name is not a price. Copy the exact model identifier before you budget anything.

## One month, one real bill

Take a document-extraction service: 800 input tokens and 300 output tokens per request, 50,000 requests a month, at DeepSeek-flash-like peak rates of $0.30/$1.20.

- Input: 40M tokens × $0.30 = $12.00
- Output: 15M tokens × $1.20 = $18.00
- Total: $30.00 for 55M tokens, a blended $0.545 per million

Output made up 27% of the tokens but 60% of the bill. That's why judging an API by its input price alone — the number most comparison tables sort by — gets the decision wrong.

## Five ways to pay less without changing vendors

1. **Cache your repeated context.** On a cached-heavy workload this is the largest single cut available, worth 95% on the affected tokens for Sonnet 5.5 and GPT-6.1 Sol.
2. **Shorten prompts.** Trimming a system prompt from 3,000 to 1,500 tokens saves $3,000 per million requests on Sonnet 5.5. You pay for every prompt token on every request.
3. **Downshift easy tasks.** Claude Haiku 5.5 costs 20× less than Sonnet 5.5 on both input and output. A 10,000-token input with a 1,000-token answer runs $0.06 on Opus 5.5, $0.0015 on Haiku 5.5 — 40× less.
4. **Batch what can wait.** 50% off at Anthropic, OpenAI, and Google; DeepSeek's off-peak hours play the same role.
5. **Move bulk work to open models.** GLM 5.3 at $1.40/$4.40 runs 30% cheaper on input and 56% cheaper on output than Sonnet 5.5, and 65%/78% cheaper than Opus 5.5. Validate quality on your own tasks first — it isn't the same model.

## Vynaris: list price plus a small, visible fee

If you run agents, you've probably noticed the pattern: your stack pays frontier prices for tool calls and classification work an 8B model would pass. Vynaris is an inference gateway built around exactly that gap. You point your app at an OpenAI-compatible endpoint (`api.vynaris.com/v1`), and each request goes to a model the router's evals say can handle it. The billing is unusual in a good way: you pay the provider's list price for the model that actually served the request, plus a fee of 3% on your first $500 of monthly usage and 1% after that. A $500 top-up switches you to the 1% rate immediately for the calendar month.

Every response comes with a receipt — in the headers and an exportable ledger — showing the model, the provider cost, the Vynaris fee, and the final charge, along with what the direct call would have cost. That receipt is the whole trust model: at the end of each month the ledger tells you whether routing saved more than the fee, and if it didn't, you stop.

All current plans:

| Plan | Price | What you get | Buy |
| --- | --- | --- | --- |
| Pay-as-you-go | No subscription | Provider list price + 3% fee on the first $500 of monthly usage, 1% after; prepaid top-ups from $20; credit never expires | [Start pay-as-you-go](https://vynaris.com/pricing?via=i7m8f9h4) |
| S | $20/month | Adds $20 of API credit at each renewal; unused credit rolls over | [Buy the S plan](https://vynaris.com/pricing?via=i7m8f9h4) |
| L | $50/month | $50 of monthly credit, plus access to privately hosted uncensored models and Monero payment (+20%) | [Buy the L plan](https://vynaris.com/pricing?via=i7m8f9h4) |
| XL | $150/month | $150 of monthly credit, plus hosted uncensored models and Monero payment (+20%) | [Buy the XL plan](https://vynaris.com/pricing?via=i7m8f9h4) |

Every plan shares the same terms: no overages (requests stop when your balance hits zero, so a runaway agent can't produce a surprise invoice), rollover on unused credit, and live fee terms on the pricing page — 👉 [check the current rates and top-up rules](https://vynaris.com/pricing?via=i7m8f9h4) before you fund the account.

The hosted models on L and XL are reduced-refusal variants with 128K context, no prompt or output retention, and published per-token rates: Qwen3.6-35B-A3B-uncensored at $1/$5, Qwen3.8-27B-uncensored at $1/$7, DeepSeek-V4-Flash-uncensored at $2/$11, and GLM-5.3-uncensored at $5/$20. Those rates run well above the makers' own APIs — DeepSeek's official flash tier is $0.30/$1.20 — so what you're buying is guaranteed anonymity and no retention, not a bargain. Payment goes by card, local methods, or stablecoins on any plan; Monero is available on L and XL at a 20% surcharge, credited after two network confirmations.

## When going direct is still the right call

Calling a provider directly costs list price with no fee, so in three situations Vynaris would be pure overhead:

- **You call exactly one provider and one model**, and never plan to mix. There's nothing for the router to optimize.
- **Most of your volume is batch.** Batch requests run through the original providers at 50% off anyway, and that surface stays with them — the gateway covers chat completions; embeddings, image generation, and audio still belong to the provider you'd call directly.
- **You never look at per-request costs.** If receipts and spend caps don't change how you operate, 1–3% buys you nothing.

The math on the fee, for the record: at $2,000 of monthly list-price spend with a $500 top-up, you'd pay $15 on the first $500 and 1% on the rest — $30 total, an effective 1.5%. The fee is capped at 3% and the receipts make it auditable line by line, so "does this pay for itself" is a question your own ledger answers, not a vendor claim you have to take on faith.

Where it clearly earns the fee is a mixed agent workload. Frontier calls stay put; classification, extraction, and tool calls route down to models like Haiku 5.5 that do them for a fraction of the price. The Opus decision illustrates the logic: one Sonnet retry on a 10k/1k request costs $0.06 — the same as an Opus 5.5 call — so for multi-step runs and large refactors, paying Opus and avoiding retries is the cheaper path, while simple calls belong on a cheaper model. A router that automates that split, bills it transparently, and lets you verify it monthly is charging you 1–3% to run a policy most teams never get around to enforcing.

## A quick way to decide

- High volume, one provider, batchable jobs → go direct and use the batch API at 50% off.
- Agents that mix frontier and small models, or you want per-request cost receipts, prepaid spend caps, or anonymous payment options → 👉 [get a Vynaris API key](https://vynaris.com/?via=i7m8f9h4) and let the ledger tell you within a month whether it's paying for itself.
- You need hosted uncensored models with no prompt or output retention → the L or XL plan is the only place they're offered.

Whichever route you take, price your own token mix before you commit: output share, cache hit rate, and prompt length move the bill more than the difference between any two providers' list prices.
