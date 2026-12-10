<p align="center"><a href="https://quotum.org"><img src="https://raw.githubusercontent.com/qvotvm/.github/main/profile/banner.png" alt="quotum.org banner: a hundred seats on the Venice API, paid for by trading tax" width="100%"></a></p>

<p align="center">
<a href="https://quotum.org/seat"><img alt="seats held" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fquotum.org%2Fapi%2Fusage.json&query=%24.days%5B-1%3A%5D.live&label=seats%20held&suffix=%20of%20100&color=180b51&style=flat-square"></a>
<a href="https://quotum.org/usage"><img alt="seats that spent since the last bell" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fquotum.org%2Fapi%2Fusage.json&query=%24.days%5B-1%3A%5D.active&label=spending%20since%20the%20last%20bell&suffix=%20seats&color=4b3bb0&style=flat-square"></a>
<a href="https://quotum.org/usage"><img alt="bells rung" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fquotum.org%2Fbells.json&query=%24.latestCompleted&label=bells%20rung&color=180b51&style=flat-square"></a>
<a href="https://x.com/quotumorg"><img alt="X @quotumorg" src="https://img.shields.io/badge/X-%40quotumorg-0b0b0b?style=flat-square&logo=x&logoColor=white"></a>
<a href="https://quotum.org/discord"><img alt="Discord" src="https://img.shields.io/badge/Discord-quotum-4b3bb0?style=flat-square&logo=discord&logoColor=white"></a>
</p>

# quotum

one key for inference. an OpenAI-compatible API on Robinhood Chain: frontier models through Venice and Officina models on GPUs we run, on one key. seats are paid by the trading tax of the QUOTUM token, and what they leave unspent buys and burns QUOTUM at the 20:00 UTC bell.

```
base_url = https://api.quotum.org/v1
```

## three ways in

- **pay-as-you-go**: request an API key at [quotum.org](https://quotum.org), top up in USDG on Robinhood Chain, pay the listed model price per call. each call returns a billing id you can read back or export as CSV. any wallet can sign in.
- **seat**: stake QUOTUM at [quotum.org/seat](https://quotum.org/seat) for a seat key. seats get free tokens every day, inside the daily limit. leaving returns the stake.
- **x402**: an agent pays for a single call with one USDG payment, no key to hold, settled by our facilitator on Robinhood Chain.

keep the SDK you already use and change `base_url`. agents read [quotum.org/llms.txt](https://quotum.org/llms.txt) and wire the key themselves. models and prices: [quotum.org/models](https://quotum.org/models). docs: [quotum.org/docs](https://quotum.org/docs).

## the bell

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qvotvm/.github/main/profile/bells-dark.svg">
  <img alt="inference spent and QUOTUM burned, per bell" src="https://raw.githubusercontent.com/qvotvm/.github/main/profile/bells-light.svg" width="100%">
</picture>

each bell is a public transaction. the chart is redrawn from [quotum.org/api/usage.json](https://quotum.org/api/usage.json) after each bell. tokens, requests and burns per session: [quotum.org/stats](https://quotum.org/stats).

## in Hermes Agent

- [hermes-quotum](https://github.com/qvotvm/hermes-quotum): your quotum key as a model provider. `hermes plugins install quotum`, then `hermes usage` shows the limit, spend and the time to the bell.
- [t.me/qvotvm](https://t.me/qvotvm): the bell card after each bell.

## vote

QUOTUM holders vote on proposals at [quotum.org/governance](https://quotum.org/governance). a ballot is a signed message, not a transaction. receipts are copied to [qip-1-receipts](https://github.com/qvotvm/qip-1-receipts). votes happen on quotum.org.

## also from quotum

- [quotumorg](https://github.com/quotumorg): the x402 facilitator on Robinhood Chain and the Hermes Agent plugins rh-preflight (with HEY Research Lab), precedent-log and exfilbar.
- [hermes-team-kit](https://github.com/qvotvm/hermes-team-kit): a Hermes Agent team that can't approve its own work. a Telegram gate no model reads, a spend breaker and a daily ledger.
- [copperplate](https://github.com/qvotvm/copperplate): an agent skill for Claude Code, Codex and Hermes that engraves a fictional share certificate for a company you describe in one line.

<p align="center"><sub><a href="https://quotum.org">quotum.org</a> · <a href="https://quotum.org/docs">docs</a> · <a href="https://x.com/quotumorg">X</a> · <a href="https://quotum.org/discord">Discord</a> · <a href="https://t.me/qvotvm">Telegram</a> · issues go to each repo</sub></p>
