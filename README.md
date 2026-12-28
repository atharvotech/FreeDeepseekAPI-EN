# FreeDeepseekAPI-EN

<p align="center">
  <strong>Local OpenAI-compatible API proxy for DeepSeek Web Chat — English Edition</strong>
</p>

<p align="center">
  <a href="https://github.com/atharvotech/FreeDeepseekAPI-EN/blob/main/LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green.svg" /></a>
  <img alt="Node.js 18 plus" src="https://img.shields.io/badge/node-18%2B-339933.svg" />
  <img alt="No npm dependencies" src="https://img.shields.io/badge/dependencies-0-blue.svg" />
  <img alt="OpenAI compatible" src="https://img.shields.io/badge/OpenAI-compatible-111111.svg" />
</p>

> 🌍 **Global English Version:** This is the English-translated and globally adapted edition of the proxy. Core logic belongs to the original author, [ForgetMeAI](https://github.com/ForgetMeAI/FreeDeepseekAPI). This edition is maintained and translated for the global open-source community by [Atharvotech](https://github.com/atharvotech).
>
> Original project: **https://github.com/ForgetMeAI/FreeDeepseekAPI** · Telegram: **https://t.me/forgetmeai**

FreeDeepseekAPI starts a local API server for **DeepSeek Web Chat** ([chat.deepseek.com](https://chat.deepseek.com)) and lets you connect DeepSeek Web to Open WebUI, LiteLLM, Hermes, Claude Code, OpenAI SDK-style clients, and other OpenAI-compatible LLM tools.

It works through your regular logged-in DeepSeek account in a dedicated browser profile. The local server accepts API requests and talks to DeepSeek Web on its own using the saved browser session.

> ⚠️ Unofficial & Independent Project: FreeDeepseekAPI-EN is an independent, community-maintained interoperability tool for local development and testing. It is not affiliated with, endorsed by, or sponsored by DeepSeek. All product names and trademarks belong to their respective owners. It works solely with a user's own authenticated browser session and does not bypass login, captcha, or 2FA checks. DeepSeek can change its web interface at any time; for production workloads, use the official DeepSeek API, **Only for Educational purposes**

## Table of Contents

- [What this gives you](#-what-this-gives-you)
- [Features](#-features)
- [Quick start](#-quick-start)
- [Windows launch](#-windows-launch)
- [Linux / Chromium launch](#-linux--chromium-launch)
- [VPS / headless launch](#-vps--headless-launch)
- [Persistent VPS service (systemd)](#-persistent-vps-service-systemd)
- [Rootless Podman](#-rootless-podman)
- [Diagnostics / doctor](#-diagnostics--doctor)
- [Session reuse and chat reset](#-session-reuse-and-chat-reset)
- [Multi-account pool](#-multi-account-pool)
- [Console auth ideas](#-console-auth-ideas)
- [Verifying it works](#-verifying-it-works)
- [Usage examples](#-usage-examples)
  - [Chat Completions](#chat-completions)
  - [Reasoning](#reasoning)
  - [Web search](#web-search)
  - [Streaming](#streaming)
  - [Anthropic Messages API](#anthropic-messages-api)
  - [OpenAI Responses API](#openai-responses-api)
  - [Tool calling](#tool-calling)
- [Models](#-models)
  - [Unified DeepSeek Web mode](#unified-deepseek-web-mode-since-10-sep-2026)
  - [Working aliases](#working-aliases)
  - [Images / vision](#-images--vision)
- [Endpoints](#-endpoints)
- [Open WebUI](#-open-webui)
- [Update login](#-update-login)
- [Tests](#-tests)
- [Project status](#-project-status)
- [Credits and license](#-credits-and-license)

---

## ✨ What this gives you

- Use DeepSeek Web as a local API endpoint.
- Connect DeepSeek to Open WebUI and other OpenAI-compatible clients.
- Get regular JSON responses or streaming SSE.
- Use reasoning models with a separate `reasoning_content`.
- Work with the Anthropic Messages API shim for Claude Code / Anthropic SDK.
- Use the OpenAI Responses API shim for new OpenAI/Codex-style clients.
- Keep separate web sessions for different agents or users.
- Send images to DeepSeek through OpenAI, Anthropic, and Responses-style requests.
- Run it on Windows, Linux, macOS, a VPS with systemd, or rootless Podman.

## 🚀 Features

- **OpenAI-compatible API:** `POST /v1/chat/completions`
- **Anthropic-compatible shim:** `POST /v1/messages`
- **OpenAI Responses shim:** `POST /v1/responses`
- **Streaming:** live SSE chunks for plain answers, keep-alives for buffered tool turns, and regular non-stream JSON responses
- **Reasoning output:** separate `reasoning_content` for thinking models
- **Tool calling:** parsing for OpenAI tools, Anthropic tools, and Responses function tools
- **Model capabilities:** `GET /v1/model-capabilities` with alias → real model mapping and flags
- **Agent sessions:** separate DeepSeek session per `user` / agent id, with history deltas and safe rollover
- **Multi-account pool:** sticky accounts, automatic failover, and rate-limit cooldowns
- **Image uploads:** PNG, JPEG, WebP, and GIF support through the unified DeepSeek Web mode
- **Deployment ready:** `.env` support, `x-api-key` authentication, systemd unit, and rootless Podman container
- **Zero dependencies:** Node.js 18+ for the proxy (Node.js 22+ for `npm run auth`), with no npm dependencies

---

## ⚡ Quick start

```bash
git clone https://github.com/atharvotech/FreeDeepseekAPI-EN.git
cd FreeDeepseekAPI-EN
npm run auth
npm start
```

`npm run auth` opens the authorization menu:

1. Select option `1`.
2. Sign in to DeepSeek in the dedicated Chrome profile.
3. Send a short message such as `ok`.
4. Return to the terminal and press Enter.

> `npm run auth` uses the WebSocket built into Node.js, so it needs **Node.js 22+**.
> The proxy itself runs on **Node.js 18+**. On older Node versions, import an
> existing `deepseek-auth.json` with `npm run auth:import`.

`npm start` shows the launch menu:

- `1` — sign in / refresh DeepSeek login
- `2` — import an auth file / cookies
- `3` — show models and statuses
- `4` — start the proxy (default; just press Enter)
- `5` — exit

You can place settings in `.env` (copy `.env.example` as a starting point).
`npm start`, `npm run auth`, and `npm run doctor` load it automatically.
Environment variables take precedence over values in `.env`.

For a headless/CI launch without the menu:

```bash
NON_INTERACTIVE=1 npm start
# or
SKIP_ACCOUNT_MENU=1 npm start
```

By default, the server listens on:

```text
http://localhost:9655
```

By default, the proxy is reachable only from this computer. To expose it on the
network, explicitly set the host and a separate proxy key:

```bash
HOST=0.0.0.0 PROXY_API_KEY='replace-with-a-long-random-value' npm start
```

Clients can then send the key as `Authorization: Bearer <key>` or as
`x-api-key: <key>` (the latter is how Anthropic SDKs send it). Without
`PROXY_API_KEY`, non-health endpoints remain unauthenticated — do not expose
such an instance to the network.

Browser requests are allowed from loopback origins. If a UI is served from a
different address, add its exact origin as a comma-separated list, for example
`PROXY_CORS_ORIGINS=https://ui.example.com,http://192.168.1.20:3000`.

---

## 🪟 Windows launch

```powershell
git clone https://github.com/atharvotech/FreeDeepseekAPI-EN.git
cd FreeDeepseekAPI-EN
npm run auth
npm start
```

If Chrome is installed in a non-standard location, set the path explicitly:

```powershell
$env:CHROME_PATH="C:\Program Files\Google\Chrome\Application\chrome.exe"
npm run auth
```

If Chrome is not found, `npm run auth` prints ready-to-use instructions for
Windows/macOS/Linux instead of a cryptic stack trace.

---

## 🐧 Linux / Chromium launch

```bash
git clone https://github.com/atharvotech/FreeDeepseekAPI-EN.git
cd FreeDeepseekAPI-EN
CHROME_PATH=$(which chromium) npm run auth
npm start
```

If Chromium has a different binary name:

```bash
CHROME_PATH=$(which chromium-browser) npm run auth
# or
CHROME_PATH=$(which google-chrome) npm run auth
```

---

## 🖥 VPS / headless launch

The most reliable flow when the server has no Chrome:

1. On a home PC with a GUI/Chrome:

    ```bash
    npm run auth
    ```

2. Copy `deepseek-auth.json` to the VPS:

    ```bash
    scp deepseek-auth.json user@your-vps:/opt/FreeDeepseekAPI/deepseek-auth.json
    ```

3. On the VPS, import/verify the file and set safe permissions:

    ```bash
    cd /opt/FreeDeepseekAPI
    npm run auth:import -- --input ./deepseek-auth.json
    npm run doctor -- --offline
    ```

4. Start the proxy without the interactive menu:

    ```bash
    NON_INTERACTIVE=1 npm start
    ```

You can import not only an existing `deepseek-auth.json`, but also a browser
cookie export:

```bash
DEEPSEEK_TOKEN="<token>" npm run auth:import -- --input ./cookies.json
```

> ⚠️ **Important:** `deepseek-auth.json` grants access to your DeepSeek Web
> login. Never commit or publish it, and keep its permissions at `0600`.

---

## 🛠 Persistent VPS service (systemd)

If you prefer not to use a container, the proxy can run as a system service
under a dedicated user. It restarts on failure and starts automatically with
the server. Node.js 18+ is required (`node` in `/usr/bin` or `/usr/local/bin`).

```bash
# 1. Service user and code
sudo useradd --system --home /opt/FreeDeepseekAPI --shell /usr/sbin/nologin freedeepseek
sudo git clone https://github.com/atharvotech/FreeDeepseekAPI-EN /opt/FreeDeepseekAPI

# 2. Secrets: the auth file created by `npm run auth` on your home PC and a client key
sudo install -d -m 0750 -o root -g freedeepseek /etc/free-deepseek-api
sudo install -m 0600 -o freedeepseek -g freedeepseek ./deepseek-auth.json /etc/free-deepseek-api/deepseek-auth.json
openssl rand -hex 32 | sudo install -m 0600 -o freedeepseek -g freedeepseek /dev/stdin /etc/free-deepseek-api/proxy-api-key

# 3. Service
sudo cp /opt/FreeDeepseekAPI/deploy/free-deepseek-api.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now free-deepseek-api

# 4. Checks
curl -fsS http://127.0.0.1:9655/readyz
sudo -u freedeepseek env DEEPSEEK_AUTH_PATH=/etc/free-deepseek-api/deepseek-auth.json node /opt/FreeDeepseekAPI/scripts/doctor.js
journalctl -u free-deepseek-api -f
```

- The service listens only on `127.0.0.1:9655` and requires a key
  (`Authorization: Bearer <key>` or `x-api-key`). The key is stored in
  `/etc/free-deepseek-api/proxy-api-key`.
- For external access, use a reverse proxy with HTTPS (nginx/Caddy) or an SSH
  tunnel. If you really need to listen on the network directly, set
  `HOST=0.0.0.0` in `/etc/free-deepseek-api/env` (any `DEEPSEEK_*` settings
  can go there too).
- To update: `cd /opt/FreeDeepseekAPI && sudo git pull && sudo systemctl restart free-deepseek-api`.
- For a new DeepSeek login, install the file with the same command so ownership
  and permissions are preserved, then restart the service:
  `sudo install -m 0600 -o freedeepseek -g freedeepseek ./deepseek-auth.json /etc/free-deepseek-api/deepseek-auth.json && sudo systemctl restart free-deepseek-api`.

---

## 🦭 Rootless Podman

The container is meant only for non-interactive proxy launch. Do the browser
authorization on the host with `npm run auth`; auth scripts and
`deepseek-auth.json` are not copied into the image.

Run Podman as a regular user, without `sudo`.

1. Build a local image:

    ```bash
    podman build --format docker --tag localhost/free-deepseek-api:local --file Containerfile .
    ```

    > `--format docker` is required: with OCI format (Podman's default), the
    > `HEALTHCHECK` instruction is silently dropped.

2. Pass DeepSeek auth and a separate proxy key through Podman secrets:

    ```bash
    podman secret create --replace free-deepseek-auth ./deepseek-auth.json
    ```

    ```bash
    printf 'Proxy API key: '
    IFS= read -r -s PROXY_API_KEY
    printf '\n'
    printf '%s' "$PROXY_API_KEY" |
      podman secret create --replace free-deepseek-proxy-key -
    ```

    Use a long random key. The value stays in the `PROXY_API_KEY` variable of
    the current shell so you can test the API; it does not go into the image or
    the Podman command line.

3. Run the container with minimal privileges:

    ```bash
    podman run --detach \
      --name free-deepseek-api \
      --publish 127.0.0.1:9655:9655 \
      --secret free-deepseek-auth,target=deepseek-auth.json,uid=1000,gid=1000,mode=0400 \
      --secret free-deepseek-proxy-key,target=proxy-api-key,uid=1000,gid=1000,mode=0400 \
      --read-only \
      --cap-drop=ALL \
      --security-opt=no-new-privileges \
      localhost/free-deepseek-api:local
    ```

    Inside the container, `NON_INTERACTIVE=1`, `HOST=0.0.0.0`, and the paths to
    both secrets are pre-set. `REQUIRE_PROXY_API_KEY=1` prevents the container
    from starting if the key secret is missing or empty. On the host, the port
    is published only on `127.0.0.1`; do not remove that address without a
    separate network firewall/access policy.

4. Check liveness, account readiness, and the protected endpoint:

    ```bash
    podman healthcheck run free-deepseek-api
    curl --fail http://127.0.0.1:9655/readyz
    curl --fail \
      -H "Authorization: Bearer $PROXY_API_KEY" \
      http://127.0.0.1:9655/v1/models
    ```

    The built-in healthcheck checks the local `/health` endpoint (whether the
    process is alive). `/readyz` additionally returns `503` if no DeepSeek auth
    account is currently ready to serve requests. Container diagnostics:

    ```bash
    podman logs free-deepseek-api
    podman inspect --format '{{.State.Health.Status}}' free-deepseek-api
    ```

    Stop and remove the container along with the saved Podman secrets:

    ```bash
    podman stop free-deepseek-api
    podman rm free-deepseek-api
    podman secret rm free-deepseek-auth free-deepseek-proxy-key
    unset PROXY_API_KEY
    ```

    When rotating auth or the proxy key, replace the corresponding secret and
    recreate the container so behaviour does not depend on the Podman version.

---

## 🩺 Diagnostics / doctor

```bash
npm run doctor
# without making network requests to DeepSeek:
npm run doctor -- --offline
```

`doctor` checks:

- whether `deepseek-auth.json` / `DEEPSEEK_AUTH_DIR` is found;
- whether the JSON is valid;
- whether `token`, `cookie`, and `wasmUrl` are present;
- whether file permissions are safe on macOS/Linux (`0600`);
- in normal mode, whether the DeepSeek PoW endpoint is reachable.

If you see `data.biz_data is null`, `fetch failed`, `401/403/429`, or
Hermes/OpenCode cannot see the models, run `npm run doctor` first.

---

## ♻️ Session reuse and chat reset

FreeDeepseekAPI does not create a new DeepSeek chat for every HTTP request
without reason. Here is how it works:

- One `x-agent-session`, `session`, or `user` maps to one DeepSeek chat session.
- If a session id already exists, the proxy reuses it and continues the chain through `parent_message_id`.
- Agents (Hermes, Cline, Claude Code, OpenCode, and others) send the full history on every request. The proxy remembers which messages are already in the DeepSeek chat and sends **only the new ones** to the live chat (tool results, the new question) plus a short reminder about the tool-call format. Earlier, the entire dialogue (up to 80,000 characters) was resent at every step, chat context grew quadratically, and after a dozen steps DeepSeek started returning empty answers, saying "Content too long", or stopping tool calls (#23, #30).
- If the client changes the history (compacts/edits it), changes the system prompt, or changes the tool set, a new DeepSeek chat opens with the full prompt.
- Auto-reset happens on TTL expiry, a DeepSeek session error, an overly long message chain, or when the chat exceeds `DEEPSEEK_MAX_SESSION_CHARS` characters (by default 3 × `DEEPSEEK_MAX_PROMPT_CHARS`).
- Concurrent requests from the same agent (for example, background reviews in Hermes) do not mix in one chat: the second request is served in a separate temporary DeepSeek chat.
- Local history is kept as a short context so a new DeepSeek session can continue the conversation.
- Long agent requests are capped at `DEEPSEEK_MAX_PROMPT_CHARS` (default 80,000 characters) before sending: the start of the task, fresh tool results, and the tool adapter are preserved.
- If the client already sent multi-turn history, the local recovery history is not added a second time.
- An empty response is retried at most `DEEPSEEK_MAX_RETRIES` times (default 2), and the context is reduced on each retry.
- Long generations (thinking) are not killed by the connect timeout: a stream is limited by the gap between data chunks (`DEEPSEEK_STREAM_IDLE_TIMEOUT_MS`, default 60 seconds) and by an overall cap (`DEEPSEEK_STREAM_MAX_MS`, 10 minutes).

Explicitly set an agent/session:

```bash
curl -X POST http://localhost:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "x-agent-session: my-agent" \
  -d '{"model":"deepseek-chat","messages":[{"role":"user","content":"Hello"}]}'
```

View active sessions:

```bash
curl http://localhost:9655/v1/sessions
```

Reset one session:

```bash
curl -X POST "http://localhost:9655/reset-session?agent=my-agent"
```

Reset all sessions:

```bash
curl -X POST "http://localhost:9655/reset-session?agent=all"
```

Why chats still appear in DeepSeek Web: the proxy uses the internal Web Chat
API, and DeepSeek stores the real chat sessions on its side. That is normal for
a web proxy. Session reuse exists to avoid spawning new chats unnecessarily
and to reset cleanly only when the chain is stale or broken.

---

## 👥 Multi-account pool

You can attach multiple auth files. The right model is a sticky account per
agent/session — the proxy does not switch accounts inside a live DeepSeek
session. If an account gets `401/403/429` and enters cooldown, the session is
safely reset and a new request can move to another available account.

Option 1 — a directory of auth files:

```bash
mkdir -p accounts
cp deepseek-auth-main.json accounts/main.json
cp deepseek-auth-backup.json accounts/backup.json
chmod 600 accounts/*.json
DEEPSEEK_AUTH_DIR=./accounts NON_INTERACTIVE=1 npm start
```

Option 2 — a file list:

```bash
DEEPSEEK_AUTH_PATH="./accounts/main.json,./accounts/backup.json" NON_INTERACTIVE=1 npm start
```

How the pool works:

- A new agent/session gets an available account in round-robin order.
- The chosen account is pinned to the session (`sticky`).
- On `401`, `403`, or `429`, the account enters cooldown and the request is retried on another ready account.
- DeepSeek's "Too many messages" reply also counts as a rate limit: the account gets a short cooldown (`DEEPSEEK_RATE_LIMIT_COOLDOWN_MS`, default 60 seconds). If no other account is available, the client receives `429` with `Retry-After`.
- If a session's sticky account is in cooldown, the old DeepSeek session is reset so it does not keep hitting a rate-limited/expired account.
- Account status is visible in `/health` without auth file paths or file names.
- Auth files must be stored with `0600` permissions.

Configure the main cooldown:

```bash
DEEPSEEK_ACCOUNT_COOLDOWN_MS=600000 npm start
```

---

## 🔑 Console auth ideas

The password flow from PR #3 can be implemented, but it is safer not to store
the password and not to make it the default. A proper implementation:

1. `npm run auth:console` asks for email/phone and password through a hidden prompt.
2. The password stays only in process memory — never written to files, logs, or history.
3. The script repeats the Web login flow through `fetch`/CDP: gets a captcha/verify challenge, gives the user a link/code, and waits for confirmation.
4. After a successful login, only a standard-format `deepseek-auth.json` is saved.
5. If DeepSeek asks for captcha/2FA, the script honestly says "open the link, complete the check, press Enter" instead of trying to bypass protection.
6. For VPS use, the better mode is `auth:console --no-save-password --output deepseek-auth.json`.

Minimal safe MVP: interactive console auth only, with no password from env. An
acceptable automation variant is `DEEPSEEK_EMAIL=... npm run auth:console`, but
the password is still entered through a hidden prompt.

---

## ✅ Verifying it works

```bash
curl http://localhost:9655/
curl http://localhost:9655/v1/models
curl http://localhost:9655/v1/model-capabilities
```

If everything is fine, `/health` returns the server status, the list of
supported aliases, and `config_ready: true`.

---

## 🧪 Usage examples

### Chat Completions

```bash
curl -X POST http://localhost:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Hi! Answer in one sentence."}],
    "stream": false
  }'
```

### Reasoning

```bash
curl -X POST http://localhost:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-reasoner",
    "messages": [{"role": "user", "content": "Answer briefly: why is the sky blue?"}],
    "stream": false
  }'
```

With `stream: true`, a plain answer request (no `tools`) is sent to the client
as DeepSeek writes it: first the reasoning, then the answer text. If the request
includes `tools`, the reply may be a tool call, so the proxy waits for the end
and delivers it in one piece. While waiting, it sends an SSE comment
`: keep-alive` every `DEEPSEEK_STREAM_KEEPALIVE_MS` (10 seconds) so clients do
not drop the connection on a timeout. An error that occurs after the stream has
started is delivered as an `error` event inside the stream (OpenAI and
Anthropic SDKs turn it into an exception); before the stream starts, it is a
normal HTTP status.

For reasoning models, the API returns the chain of thought separately from the
final answer:

- non-stream: `choices[0].message.reasoning_content`
- stream: `choices[0].delta.reasoning_content`
- usage: `usage.completion_tokens_details.reasoning_tokens`

`reasoning_tokens` is an approximate estimate based on the extracted DeepSeek
Web `THINK` text, because the web stream does not provide official per-reasoning
token usage.

### Web search

```bash
curl -X POST http://localhost:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat-search",
    "messages": [{"role": "user", "content": "Find a fresh fact about DeepSeek and answer briefly."}],
    "stream": false
  }'
```

### Streaming

```bash
curl -N -X POST http://localhost:9655/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Write a short joke."}],
    "stream": true
  }'
```

### Anthropic Messages API

```bash
curl -X POST http://localhost:9655/v1/messages \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "max_tokens": 512,
    "messages": [{"role": "user", "content": "Answer exactly OK"}],
    "stream": false
  }'
```

For Claude Code, point the backend directly at the proxy:

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:9655"
export ANTHROPIC_AUTH_TOKEN="dummy-key"
export CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1
claude --model deepseek-chat
```

### OpenAI Responses API

```bash
curl -X POST http://localhost:9655/v1/responses \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "input": "Answer exactly OK",
    "stream": false
  }'
```

### Tool calling

FreeDeepseekAPI accepts:

- OpenAI `tools`;
- Anthropic `tools`;
- Responses API function tools.

The proxy asks DeepSeek to return a strict JSON tool call, but it can also parse
fallback formats:

- `TOOL_CALL:`
- fenced JSON with an explicit `tool_call`, `tool_calls`, or `function_call` envelope
- `<tool_call>...</tool_call>`
- DeepSeek DSML (`<｜DSML｜tool_calls>...`) and the Web variant `<｜｜DSML｜｜ Tool Calls>`

Common model mistakes are repaired during parsing: unescaped backslashes in
Windows paths (`"C:\git\src\index.ts"`) and literal newlines inside string
arguments. Code blocks in another language (```` ```csharp ````,
```` ```python ````) are never treated as tool calls.

---

## 🧠 Models

`GET /v1/models` returns only aliases that are currently verified and working
through this proxy.

### Unified DeepSeek Web mode (since 10 Sep 2026)

On 10 September 2026, DeepSeek merged the Instant ("Fast"), Expert, and Vision
modes in its web chat into a single smart mode on **DeepSeek-V4.1-Flash**, and
on 14 September it retired V4 Pro. There is no model switcher any more — only
DeepThink (`thinking_enabled`) and Search (`search_enabled`) remain (#31).

All aliases therefore send the same `model_type: "default"` to the Web API and
differ only by those two flags. Old names (`deepseek-expert`,
`deepseek-v4-pro`, and so on) are kept so existing client configs do not break,
and are marked as `deprecated` in `/v1/model-capabilities`. If DeepSeek changes
the `model_type` value again, you can override it with `DEEPSEEK_MODEL_TYPE`
(an empty value omits the field).

### Working aliases

| Alias | DeepThink | Web search | Notes |
| --- | --- | --- | --- |
| `deepseek-chat` | no | no | base chat |
| `deepseek-default` | no | no | compatibility alias |
| `deepseek-v4-flash` | no | no | official API name |
| `deepseek-v4.1-flash` | no | no | current web chat model |
| `deepseek-v3` | no | no | deprecated alias |
| `deepseek-reasoner` | yes | no | `thinking_enabled=true` |
| `deepseek-r1` | yes | no | R1-compatible alias |
| `deepseek-chat-search` | no | yes | web search |
| `deepseek-default-search` | no | yes | web search alias |
| `deepseek-reasoner-search` | yes | yes | reasoning + search |
| `deepseek-r1-search` | yes | yes | R1-compatible + search |
| `deepseek-expert` | yes | no | deprecated: Expert merged into the unified mode |
| `deepseek-v4-pro` | yes | no | deprecated: V4 Pro retired; served by V4.1 Flash |
| `deepseek-expert-search` | yes | yes | deprecated alias; now works |

Full mapping:

```bash
curl http://localhost:9655/v1/model-capabilities
```

### 🖼 Images / vision

Image sending was verified against the live DeepSeek Web API on 7 October 2026
using `deepseek-vision`: multipart upload, file processing from `PENDING`
through `PARSING` to `SUCCESS`, a file ID reference in the completion, and a
visual answer with readable text, colours, and element positions. Nearly square
rectangles were called squares by the model, so shape-recognition accuracy
should be checked for your specific use case.

Image uploads are enabled by default. To stop sending images to DeepSeek,
explicitly set `DEEPSEEK_IMAGE_UPLOAD=0`:

```bash
DEEPSEEK_IMAGE_UPLOAD=0 npm start
```

- Inline images are supported: OpenAI `image_url` / Responses `input_image` with `data:image/...;base64,...`, and Anthropic `image` with `source.type: "base64"` (including inside `tool_result`).
- Remote `https://...` image links are not downloaded (SSRF protection) — the model only sees the URL.
- PNG, JPEG, WebP, and GIF are supported; other formats (such as SVG) stay as text markers.
- An existing chat receives only images from new messages; a new chat receives the most recent `DEEPSEEK_MAX_IMAGES` (4) images from the conversation. One image can be up to `DEEPSEEK_MAX_IMAGE_BYTES` (7 MB), and the whole request up to 10 MB. Already-uploaded images are not uploaded again (30-minute cache).
- If DeepSeek cannot process an image, the request fails with `502 image_upload_failed` instead of silently returning a blind answer.
- With image upload enabled, `deepseek-vision` appears in `/v1/models` (it is the same unified mode).
- With `DEEPSEEK_IMAGE_UPLOAD=0`, images are replaced by the short marker `[Image attached; not visible through this proxy]`; their bytes are never uploaded to DeepSeek.

---

## 🔌 Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` or `/health` | proxy status |
| `GET` | `/readyz` | `200` when at least one account can serve, otherwise `503` |
| `GET` | `/v1/models` | list of working OpenAI-compatible aliases |
| `GET` | `/v1/model-capabilities` | full mapping of aliases, real model, capabilities |
| `POST` | `/v1/chat/completions` | OpenAI-compatible Chat Completions |
| `POST` | `/v1/messages` | Anthropic Messages API shim |
| `POST` | `/v1/responses` | OpenAI Responses API shim |
| `GET` | `/v1/sessions` | active local agent sessions |
| `POST` | `/reset-session?agent=<id>` | reset one session |
| `POST` | `/reset-session?agent=all` | reset all sessions |

---

## 🖥 Open WebUI

Base URL for Open WebUI running in Docker:

```text
http://host.docker.internal:9655/v1
```

For a local launch without Docker:

```text
http://localhost:9655/v1
```

If `PROXY_API_KEY` is not set, you can use any API key. If it is set, the client
must send exactly that key — the proxy checks the bearer token (or `x-api-key`)
before granting access to models, sessions, and completions.

---

## 🔐 Update login

```bash
npm run auth
npm start
```

If DeepSeek starts returning `401` or `403`, or asks for a fresh PoW/session,
run `npm run auth` again to refresh the saved browser session.

Local authorization files must not be committed to GitHub:

- `deepseek-auth.json`
- `.chrome-for-testing-profile-deepseek/`
- `.env`

They are already listed in `.gitignore`.

---

## 🧪 Tests

Syntax checks, unit tests, and end-to-end tests against a local mock DeepSeek
server (no network or account needed; `node --test` requires Node.js 18.13+):

```bash
npm test
```

Live smoke tests against a running local proxy (if `PROXY_API_KEY` is set, it is
read from the environment):

```bash
BASE_URL=http://127.0.0.1:9655 MODEL=deepseek-chat npm run test:live
```

---

## 📌 Project status

FreeDeepseekAPI-EN is an experimental web-chat proxy for local use and
integrations. It depends on the current DeepSeek Web Chat contract, so when
DeepSeek makes changes, the auth/session logic or model mapping may need
updating.

If something stops working:

1. Refresh the login with `npm run auth`;
2. Check `/v1/model-capabilities`;
3. Retry the request on a fresh session;
4. If the problem persists, DeepSeek has probably changed its internal Web API.

---

## 📜 Credits and license

- **Original project:** [ForgetMeAI/FreeDeepseekAPI](https://github.com/ForgetMeAI/FreeDeepseekAPI) by ForgetMeAI ([Telegram](https://t.me/forgetmeai))
- **English edition and maintenance:** [Atharvotech](https://github.com/atharvotech) — [FreeDeepseekAPI-EN](https://github.com/atharvotech/FreeDeepseekAPI-EN)
- **License:** MIT. See [LICENSE](LICENSE) for the original copyright notice and modification notice.

---

<p align="center">
  <strong>ForgetMeAI</strong> · <a href="https://t.me/forgetmeai">Telegram</a> · English edition maintained by <strong>Atharvotech</strong>
</p>

<p align="center">
  Made with ❤️ in India | Atharvotech: Driven by logic. Powered by AI. Built for you.
</p>
