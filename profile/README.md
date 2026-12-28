<a href="https://quotum.org"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/qvotvm/.github/main/profile/banner-phone.png"><img src="https://raw.githubusercontent.com/qvotvm/.github/main/profile/banner.png" alt="quotum: one key for inference" width="100%"></picture></a>

**quotum is one API key for 400+ models:** text, images, video, audio and embeddings, in the OpenAI format. open models run on GPUs we host, and a sign-in brings free tokens for them. Claude, GPT, Gemini, Grok, Kimi and hundreds more come through Venice at a listed price.

[get a key](https://app.quotum.org/keys) · [docs](https://quotum.org/docs) · [models and prices](https://quotum.org/models) · [chat in the browser](https://app.quotum.org/chat)

## first call

[sign in](https://app.quotum.org/keys) with GitHub, Google, Discord, email or a wallet and press **Make a key**. no card needed, this call runs on free tokens.

```sh
export QUOTUM_API_KEY="your key"

curl \
  https://api.quotum.org/v1/chat/completions \
  -H "Authorization: Bearer $QUOTUM_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "officina-deepseek-v4-1-flash-1214-uncensored",
    "messages": [{
      "role": "user",
      "content": "write one line about rain"
    }]
  }'
```

on an OpenAI SDK set `base_url` to `https://api.quotum.org/v1` and retries to 0, and send a new `Idempotency-Key` with each request. python and node examples: [quickstart](https://quotum.org/docs/quickstart).

## in your coding agent

[llm-key](https://github.com/quotumorg/llm-key) runs Claude Code and Codex on DeepSeek V4.1 Flash or another model we host, and adds quotum to OpenCode and Hermes Agent.

```sh
# Claude Code or Codex, for this session
npx llm-key claude
npx llm-key codex

# OpenCode and Hermes Agent, to stay
npx llm-key
```

your Claude Code and Codex login and settings stay as they are. [setup, limits and undo](https://quotum.org/docs/agents)

## models we host

- **DeepSeek V4.1 Flash 1214 Uncensored**, 256K context<br>`officina-deepseek-v4-1-flash-1214-uncensored`
- **Qwen 4 35B A3B Uncensored**, 128K context<br>`officina-qwen4-35b-a3b-uncensored`
- **Inkling 2 Mini Uncensored**, 85K context<br>`officina-inkling-2-mini-uncensored`

these are open models, changed to refuse less. we do not save your prompts or the replies: [what we keep](https://quotum.org/docs/models#keep). to run one yourself, take [Cottus](https://huggingface.co/quotumorg/Cottus-DeepSeek-V4.1-Flash-1214-Uncensored-GGUF), our GGUF build of the same DeepSeek.

## in the browser

[app.quotum.org](https://app.quotum.org) runs on the account, free tokens and balance of your key.

- [chat](https://app.quotum.org/chat): text, pictures, video, voice and music. the first question needs no account.
- [studio](https://quotum.org/studio): paste a link to your site, get a launch film of 7 to 10 seconds.
- [swarm](https://app.quotum.org/swarm): two to five members, each a model we host, work on one question, then one sums up. early access.

## what it costs

- **free**: tokens for the models we host when you sign in, no card. [how many](https://quotum.org/docs/free)
- **pay as you go**: each call at its listed price, any model. top up by card from $5. [how it works](https://quotum.org/docs/pay-as-you-go)
- **plans**: more DeepSeek tokens a day from $6 a month. from $20, all the models we host and credit for the rest. [compare](https://quotum.org/docs/plans)

on Robinhood Chain you can also top up in USDG or take a [seat](https://quotum.org/docs/seat).

## open source

- [llm-key](https://github.com/quotumorg/llm-key): one command for Claude Code, Codex, OpenCode and Hermes Agent.
- [hermes-quotum](https://github.com/qvotvm/hermes-quotum): a Hermes Agent plugin for seat and project keys. with any other key run `npx llm-key`.
- [hermes-team-kit](https://github.com/qvotvm/hermes-team-kit): a Hermes Agent team that can't approve its own work.
- [exfilbar](https://github.com/quotumorg/exfilbar): blocks uploads a Hermes agent sends off the routes you allow.
- [precedent-log](https://github.com/quotumorg/precedent-log): answer an agent's question once, later workers reuse the ruling.
- [copperplate](https://github.com/qvotvm/copperplate): a skill that turns one line into an engraving, for Claude Code, Codex and Hermes Agent.

<p align="center"><sub><a href="https://quotum.org/llms.txt">llms.txt for agents</a> · <a href="https://quotum.org/status">status</a> · <a href="https://quotum.org/discord">Discord</a> · <a href="https://x.com/quotumorg">X</a> · <a href="https://huggingface.co/quotumorg">Hugging Face</a> · issues go to each repo</sub></p>
