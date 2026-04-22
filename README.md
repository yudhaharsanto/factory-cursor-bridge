# factory-cursor-bridge

`factory-cursor-bridge` is a small compatibility layer between Cursor and strict OpenAI-compatible APIs (for example, a local endpoint like `http://localhost:1430/v1`).

Cursor sends some request fields that many upstream providers do not accept. This bridge normalizes those requests so your model endpoint can process them reliably.

## What It Does

- Exposes OpenAI-style endpoints for Cursor
- Maps `fx-*` model names to real upstream models from your config
- Cleans and normalizes Cursor payloads before forwarding
- Supports OpenAI-compatible and Anthropic-style upstreams
- Returns responses in a format Cursor can consume

## Request Flow

```text
Cursor IDE
  -> Override OpenAI Base URL (tunnel URL)
factory-cursor-bridge (:8316)
  -> model routing from config
  -> payload normalization
  -> upstream API call
Upstream provider (e.g. localhost:1430/v1)
```

## Quick Start

### 1) Create a config file

Default location:

`~/.factory/config.json`

Example:

```json
{
  "custom_models": [
    {
      "model": "claude-opus-4.6",
      "model_display_name": "Claude Opus 4.6",
      "base_url": "http://localhost:1430/v1",
      "api_key": "your-api-key-here",
      "provider": "openai",
      "supports_images": true,
      "extra_args": {
        "reasoning_effort": "high",
        "max_tokens": 4096
      }
    }
  ]
}
```

### 2) Start the bridge

```bash
node factory-cursor-bridge.mjs
```

Optional:

```bash
FACTORY_CONFIG="/path/to/config.json" node factory-cursor-bridge.mjs
FACTORY_CURSOR_PORT=8316 node factory-cursor-bridge.mjs
```

### 3) Expose it through a tunnel

Cursor blocks direct localhost base URLs, so use a public tunnel:

```bash
cloudflared tunnel --url http://127.0.0.1:8316
```

### 4) Configure Cursor

1. Open **Settings -> Models**
2. Set **OpenAI API Key** to the `api_key` value in your config
3. Enable **Override OpenAI Base URL** and paste your tunnel URL
4. Add your custom model using the `fx-` prefix (example: `fx-claude-opus-4.6`)

## Config Reference

```json
{
  "custom_models": [
    {
      "model": "upstream-model-id",
      "model_display_name": "Name shown in Cursor",
      "base_url": "https://api.provider.com/v1",
      "api_key": "api-token",
      "provider": "openai | anthropic | generic-chat-completion-api",
      "supports_images": true,
      "extra_headers": {
        "X-Custom-Header": "value"
      },
      "extra_args": {
        "reasoning_effort": "high",
        "max_tokens": 4096
      }
    }
  ]
}
```

## Payload Compatibility (Important)

To avoid `invalid_request` errors on strict upstreams, the bridge applies these rules:

- Drops Cursor-internal `tools` and `tool_choice`
- Removes `null` values (`temperature: null`, `top_p: null`, and similar)
- Maps `max_completion_tokens` to `max_tokens`
- Sanitizes `messages`:
  - removes unsupported roles
  - removes empty content turns
  - merges consecutive turns with the same role
  - ensures a `system` turn exists
  - ensures a `user` turn exists
  - ensures the final turn is `user`

## Supported Providers

- `openai`
- `anthropic`
- `generic-chat-completion-api`

## Model Naming in Cursor

Every configured model is exposed with an `fx-` prefix:

- `claude-opus-4.6` -> `fx-claude-opus-4.6`
- `gpt-4o` -> `fx-gpt-4o`

## Bridge Endpoints

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`

## Environment Variables

- `FACTORY_CONFIG` (default: `~/.factory/config.json`)
- `FACTORY_CURSOR_PORT` (default: `8316`)
- `FACTORY_CURSOR_HOST` (default: `127.0.0.1`)
- `BEARER_TOKEN` (default: `change-me`)

## Quick Verification

```bash
curl http://127.0.0.1:8316/health
curl http://127.0.0.1:8316/v1/models
```

Sample request through the bridge:

```bash
curl http://127.0.0.1:8316/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-api-key-here" \
  -d '{
    "model": "fx-claude-opus-4.6",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello"}
    ],
    "stream": true
  }'
```

## Troubleshooting

**`Provider was unable to process your request`**

- Use the tunnel URL in Cursor, not localhost.

**`Model not found`**

- Confirm you are using the `fx-` model name.
- Check `GET /v1/models`.

**`Request payload is malformed for upstream API`**

- Restart the bridge after code changes:
  - `Ctrl+C`
  - `FACTORY_CONFIG="..." node factory-cursor-bridge.mjs`
- Make sure you're running the latest `factory-cursor-bridge.mjs`.

**Config changes are ignored**

- Check `FACTORY_CONFIG` points to the file you edited.
- Config reload is automatic (about every 5 seconds).
