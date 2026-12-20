# AI API Pricing — weekly-checked snapshot

List prices for **25 AI API models across 8 vendor groups**, in **USD per 1M tokens**. Checked by hand, with a change log.

**Live table, cost calculator and what the numbers actually mean → [zhidaily.com/en/guides/ai-api-pricing](https://zhidaily.com/en/guides/ai-api-pricing/)**  
中文：[zhidaily.com/guides/ai-api-pricing](https://zhidaily.com/guides/ai-api-pricing/)

> Last check: **2026-12-20** · 25 models · 6 price changes logged

## Prices

USD per 1M tokens. `cached` is the cache-**read** price; `—` means the vendor publishes none.

| Group | Model | Input | Output | Cached in | Context | Note |
| --- | --- | ---: | ---: | ---: | --- | --- |
| OpenAI | GPT-6 Astra | 10 | 50 | 1 | 1M |  |
| OpenAI | GPT-6.1 Sol | 2 | 10 | 0.1 | 1M |  |
| OpenAI | GPT-6.1 Terra | 1 | 5 | 0.05 | 1M |  |
| OpenAI | GPT-6 Luna | 0.1 | 0.5 | 0.01 | 1M |  |
| OpenAI | GPT-5 mini | 0.25 | 2 | 0.025 | 400K |  |
| OpenAI | GPT-5 nano | 0.05 | 0.4 | 0.005 | 400K |  |
| Anthropic | Claude Fable 5.2 | 8 | 40 | 0.2 | 1M |  |
| Anthropic | Claude Opus 5.5 | 4 | 20 | 0.2 | 1M |  |
| Anthropic | Claude Sonnet 5.5 | 2 | 10 | 0.1 | 1M |  |
| Anthropic | Claude Haiku 5.5 | 0.1 | 0.5 | 0.01 | 1M | Prompts up to 100K; above that $0.5 / $2.5 |
| Anthropic | Claude Haiku 4.5 | 1 | 5 | 0.1 | 200K |  |
| Google | Gemini 4 Argon | 4 | 20 | 0.2 | 1M | Launch price $2 / $10 through Nov 30, 2026; $4 / $20 since Dec 1 (cache $0.2) |
| Google | Gemini 4 Pro | 5 | 25 | 0.5 | 2M |  |
| Google | Gemini 3.1 Pro | 2 | 12 | 0.2 | 1M | Past a 200K prompt: $4 in / $18 out |
| Google | Gemini 4 Flash | 0.5 | 2 | 0.05 | 1M |  |
| Google | Gemini 3 Flash | 0.5 | 3 | 0.05 | 1M |  |
| Google | Gemini 2.5 Flash-Lite | 0.1 | 0.4 | 0.01 | 1M |  |
| xAI | Grok 4 | 3 | 15 | — | 256K |  |
| Qwen (Alibaba) | Qwen3.8 Max | 2 | 6 | 0.25 | 1M |  |
| Qwen (Alibaba) | Qwen3.8 Flash | 0.15 | 0.47 | 0.016 | 1M |  |
| Z.ai (Zhipu) | GLM-5 | 1 | 3.2 | 0.2 | 200K | Open weights, self-hostable |
| DeepSeek | DeepSeek-V4-Pro | 0.66 | 1.98 | 0.022 | 1M | Off-peak |
| DeepSeek | DeepSeek-V4.1-Flash | 0.15 | 0.6 | 0.003 | 1M | Off-peak; ¥1 / ¥4 in CNY |
| Open weights (third-party hosts) | gpt-oss-120b | 0.011 | 0.041 | — | — | Open weights, price varies by host |
| Open weights (third-party hosts) | Mistral Nemo | 0.029 | 0.03 | — | — | Output costs about the same as input, so it wins on write-heavy jobs |

- **OpenAI** — Four tiers per generation — Astra, Sol, Terra, Luna — a 100× price spread for far less than 100× capability. Past a 272K prompt (except Luna), the whole request bills at 2× input / 1.5× output.
- **Anthropic** — Output is exactly 5× input across the line, so talkative workloads are where Claude costs most.
- **Google** — The largest context windows (1M–2M), but Pro tiers double their input price past a 200K prompt.
- **xAI** — One flat rate across the whole 256K window — on long prompts that matters more than the unit price.
- **Qwen (Alibaba)** — International (Singapore) region rates. One price around the clock — no peak/off-peak split.
- **Z.ai (Zhipu)** — GLM weights are open and self-hostable, but the list price moved four times in three months — double-check the date on this group.
- **DeepSeek** — Listed at off-peak rates. Peak hours cost double: 01:00–04:00 and 06:00–10:00 UTC on weekdays.
- **Open weights (third-party hosts)** — No single official price — it moves with the host and the load. The savings are real; so are the rate limits.

## Files

| File | What it is |
| --- | --- |
| [pricing.json](pricing.json) | Everything: `checked`, `groups` (labels + notes), `rows`, per-model `notes` (en/zh), `changes` |
| [prices.csv](prices.csv) | Flat table for spreadsheets — one row per model, same numbers |

```jsonc
// pricing.json → rows[]
{ "group": "openai", "model": "GPT-6 Astra", "input": 10, "output": 50, "cached": 1, "ctx": "1M" }
```

- `input` / `output` — USD per 1M tokens, list price.
- `cached` — cache-read price per 1M tokens. `null` = no published cache-read price; the guide's calculator then bills at the input rate (conservative).
- `ctx` — context window as published by the vendor (`—` = not stated / varies by host).
- `cny` — only on DeepSeek rows: the vendor lists in CNY, so both the USD and CNY figures are kept rather than silently converted.
- `changes[]` — `{ at, model, field, from, to }`, price changes seen in the last 8 weeks.

## Recent price changes

| Date | Model | Field | From | To |
| --- | --- | --- | ---: | ---: |
| 2026-12-20 | Gemini 4 Argon | input | 2 | 4 |
| 2026-12-20 | Gemini 4 Argon | output | 10 | 20 |
| 2026-12-20 | Gemini 4 Argon | cached | 0.1 | 0.2 |
| 2026-11-24 | Claude Fable 5.2 | input | 10 | 8 |
| 2026-11-24 | Claude Fable 5.2 | output | 50 | 40 |
| 2026-11-24 | Claude Fable 5.2 | cached | 0.25 | 0.2 |

## How prices are checked

1. Every week, each vendor's official pricing page is checked by hand — that page is the final word.
2. As a second pair of eyes, the numbers are diffed against OpenRouter's machine-readable model list.
3. What is **not** included: batch discounts (often 50%), cache **write** (usually 1.25× input), regional or negotiated pricing, and promotional credits. Those change the real bill by more than the list price does — the guide explains each one.

Prices are list prices and change often. When a number matters, confirm it on the vendor's page; if this table disagrees with it, the vendor is right and this repo has a bug (please open an issue with the vendor URL).

## Use and attribution

Data is released under [CC BY 4.0](LICENSE). You are free to use it, including commercially — please attribute with a link, which is the whole point of publishing it:

> Source: [AI API pricing — Zhidaily](https://zhidaily.com/en/guides/ai-api-pricing/)

The live page also has a [cost calculator](https://zhidaily.com/en/guides/ai-api-pricing/#calc-title) that takes your own input/output mix, and a [FAQ](https://zhidaily.com/en/guides/ai-api-pricing/#faq-title) on the three mistakes that most inflate an API bill.

## Corrections

Found a price that is out of date? Open an issue with the model, the vendor URL, and the date you saw it. Corrections are usually merged within a few days.
