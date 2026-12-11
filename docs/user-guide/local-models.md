# Local models

## Using your own llama-server

If you already run llama-server, you can connect to it without asking Elnox to start a managed runtime. Point a custom endpoint at an
OpenAI-compatible server for full manual control — the managed runtime is
a default, not a requirement. You can enter the server root (for example
`http://127.0.0.1:8080`) or the full `/v1` URL: use the URL variant that serves your server’s OpenAI-compatible API and lists the intended model.

In Desktop, use **Settings → Providers → Custom Endpoints**. Enter the model server’s address and select a model it serves. For the terminal setup and provider selection, see [Model providers](../integrations/providers.md#custom--self-hosted-llm-providers). This page covers an already running local server; it does not promise a working managed engine download or online model catalog.
