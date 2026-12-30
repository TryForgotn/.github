<p align="center">
  <img src="banner.jpg" alt="Forgotn" width="100%">
</p>

# Forgotn

**Private AI chat. No history, no memory, no tracking.**

Forgotn is an AI chat where every conversation lives only in your open tab. Ask anything, close the tab, and it's gone. Sign in with a passkey, a Robinhood Chain wallet or 12 secret words, never an email.

[Website](https://forgotn.xyz) · [Model catalog](https://forgotn.xyz/models) · [Documentation](https://forgotn.xyz/docs) · [Roadmap](https://forgotn.xyz/roadmap) · [Privacy policy](https://forgotn.xyz/privacy) · [X](https://x.com/tryForgotn)

## How Forgotn handles your chats

In **Private mode**, which is on by default, answers come from a model that runs on Forgotn's own server. Your conversation is not sent to any AI company. The server keeps no chat history, the model has no memory between chats, and nothing is written to your browser's storage.

If you turn Private mode off, you can pick from 450+ models through OpenRouter. Your messages are then sent to that model's provider, which handles them under its own privacy policy. External models are always labeled.

The database holds only sign-in data and a counter of free messages used. Our hosting provider keeps its own infrastructure logs. The full picture is in the [privacy policy](https://forgotn.xyz/privacy).

## What you can do

| Goal | Where to start |
| --- | --- |
| Chat privately | Open [forgotn.xyz](https://forgotn.xyz) and sign in with a passkey, a wallet or a secret phrase. |
| Compare models | Check context sizes and prices in the [model catalog](https://forgotn.xyz/models). |
| Use your own API key | Paste your OpenRouter key in **Models**. It stays in the tab and is never saved. |
| Run it yourself | Clone [Forgotn](https://github.com/TryForgotn/Forgotn) and follow the steps below. |

## Run it yourself

You need Node.js 22.5 or later.

```bash
git clone https://github.com/TryForgotn/Forgotn && cd Forgotn
npm ci
cp .env.example .env
npm run dev   # http://localhost:3000
```

Set `EMBEDDED_MODEL_PATH` to a GGUF model to run fully local, or point it at Ollama or any OpenAI-compatible API. Every setting is explained in the [documentation](https://forgotn.xyz/docs).

Forgotn is open source under the MIT license.
