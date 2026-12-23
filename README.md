# Kujo OpenRouter Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/openrouter/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

OpenRouter routing and model-catalog support for Kujo, using its OpenAI-compatible inference API.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

The current source requires Kujo 1.6.0 or later. The commands below install the published v0.2.0 release.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/openrouter@v0.2.0 \
  --alias openrouter
kujo run /path/to/kennel/kennel.kujo -- install
export OPENROUTER_API_KEY=your-key
```

## 30-second quick start

```kujo
from openrouter import create_client, client_chat

client := create_client({})
request := {
    "model": "openai/gpt-5.5",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native client preserves model discovery, provider routing and preferences, fallbacks, privacy controls, usage/cost metadata, and OpenRouter response fields.

## AI SDK integration

`openrouter_provider({"model": "openai/gpt-5.5"})` supplies normalized chat and streaming semantics through the reusable compatible driver. Existing AI SDK compatibility remains intact.

## Authentication and security

Set `OPENROUTER_API_KEY` for the official OpenRouter origin. Supply a gateway’s own key explicitly when configuring another HTTPS origin. Both clients disable redirects. The native client bounds response bodies and redacts the configured key from parsed and raw receipts.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
