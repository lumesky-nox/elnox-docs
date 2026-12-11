# Model providers

Use this guide to choose a model for the current Elnox profile. This edition covers initial setup and custom endpoints, not every provider or subscription plan.

## Choose a provider

Run `elnox model` to choose a provider and default model. For a separate [agent profile](../user-guide/profiles.md), run `elnox -p <name> model` instead. Follow the provider’s key or sign-in prompts. Keep secrets out of shared files and chat.

- **OpenRouter:** Choose OpenRouter and provide your OpenRouter API key.
- **OpenAI Codex:** Choose the Codex subscription sign-in option if offered and follow its prompts. This is distinct from using an OpenAI API key. Check your account for eligibility and limits.
- **Other providers:** Use the providers shown in your installed version. A vendor subscription and a vendor API key may bill differently; confirm the terms with the provider.

## Two Commands for Model Management

Elnox has **two** model commands that serve different purposes:

| Command | Where to run | What it does |
|---------|-------------|--------------|
| **`elnox model`** | Your terminal (outside any session) | Full setup wizard — add providers, run OAuth, enter API keys, configure endpoints |
| **`/model`** | Inside an Elnox chat session | Quick switch between **already-configured** providers and models |

If you're trying to switch to a provider you haven't set up yet (e.g. you only have OpenRouter configured and want to use Anthropic), you need `elnox model`, not `/model`. Exit your session first (`Ctrl+C` or `/quit`), run `elnox model`, complete the provider setup, then start a new session.

## Custom & Self-Hosted LLM Providers

Elnox Agent works with **OpenAI-compatible API endpoints**. If a server implements `/v1/chat/completions`, you can point Elnox at it. This means you can use local models, GPU inference servers, multi-provider routers, or any third-party API.

### General Setup

Configure the endpoint in Desktop under **Settings → Providers → Custom Endpoints**, or from the terminal:

**Interactive setup (recommended):**
```bash
elnox model
# Select "Custom endpoint (self-hosted / VLLM / etc.)"
# Enter: API base URL, API key, Model name
```

For a named endpoint, use a base URL you control or trust, enter the exact model ID served by that endpoint, and use its own API key if required. Do not send a cloud provider’s key to an unrelated endpoint. For a server on your own machine, use its loopback address and configured port.
