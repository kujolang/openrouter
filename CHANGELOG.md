# Changelog

## 0.2.0 - 2026-12-22

- Retain routing preferences, tool history and streamed reasoning metadata.
- Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

- Validate native HTTPS requests and attribution headers, protect scoped credentials, and bound response bodies.
- Preserve OpenRouter routing, tool turns, and provider usage and cost receipts. Recognize incomplete and failed SSE streams.
- Pin the AI SDK dependency and require Kujo 1.6.0 or later.

## 0.1.2

- Standardized README, examples, and documentation layout.

## 0.1.0

- Initial OpenRouter client, routing controls, and AI SDK driver.
