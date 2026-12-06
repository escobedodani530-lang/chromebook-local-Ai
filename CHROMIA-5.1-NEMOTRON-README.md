# CHROMIA AI 5.1 — Nemotron Edition (Preview)

This branch adds a browser client for NVIDIA's **Nemotron 3 Nano 30B A3B FP8** through a user-configured, hosted, OpenAI-compatible inference endpoint.

## Important deployment distinction

The Hugging Face repository contains model weights; it is **not itself a ready-to-call free chat API**. The model card's tested deployment paths include NVIDIA GPU/Linux-oriented serving stacks such as vLLM and SGLang. The Chromebook (HP Chromebook x360 11 G4 EE, Celeron N5100, 8 GB RAM) cannot host this FP8 model locally. The FP8 weights are far beyond its memory budget, and the architecture still requires the complete expert weights even though only a subset of experts activates per token.

Before chat works, the user must have a provider/server that has deployed this exact model and exposes an OpenAI-compatible `/chat/completions` endpoint. The app does not assume that Hugging Face Inference Providers, OpenRouter, or any free provider currently serves this exact model. Confirm model availability, pricing, quotas, privacy, and CORS with the provider first.

## Files

- `CHROMIA-NEMOTRON-5.1.html` — standalone browser client preview.
- `CHROMIA.html` — existing local-model prototype, left unchanged.

## How to test

1. Open `CHROMIA-NEMOTRON-5.1.html` from an HTTPS host.
2. Enter the provider's OpenAI-compatible base URL (for example, a provider-issued URL ending in `/v1`).
3. Enter the exact model ID expected by that provider. The default is the Hugging Face repository ID, but a provider may require a different deployment name.
4. Enter the API key issued by that provider and select **Test connection**.
5. If the test succeeds, chat with the remote model.

The API key is held only in page memory and is not written to localStorage or the repository. It is sent to the endpoint the user enters. Do not enter a key into a page hosted by an untrusted party. Chat messages are sent to the configured remote inference provider.

## Current limitations

- This is an online-client preview, not a complete replacement for CHROMIA's offline inference engine.
- No Nemotron model weights are downloaded or run in the browser.
- The client expects an OpenAI-compatible chat-completions response and browser CORS permission.
- The app does not include a backend proxy, credential vault, account system, or provider auto-discovery.
- If a school network blocks the provider, do not evade its filter with proxies, VPNs, tunnels, or alternate hostnames. Ask school IT for approval/allowlisting.
- Conversation history is held in page memory and the latest 16 messages are sent with each request.
- The app does not expose private reasoning traces; it displays the assistant's returned answer content only.

## Model reference

https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-FP8
