---
title: "Claude Code and OpenCode on RAGaRenn's open-weight models, hardened"
categories: [linux, llm, ragarenn, claude-code, opencode, security]
place: Rennes, France
---

How to drive [RAGaRenn](https://projet-air.univ-rennes.fr/faq-ragarenn)'s open-weight models (Mistral Small 4, Qwen 3.8, Gemma 4…) from two coding agents: **OpenCode**, which talks to RAGaRenn directly, and **Claude Code**, through a local 9router proxy that is locked down first.

<!--more-->

This builds on Corentin Val's tutorial, [Local Claude Code setup via 9router to RAGaRenn](https://gitlab.aqmo.org/public-rudi/ragarenn/claude-code-9router-ragarenn) (June 2026). His write-up gives the architecture and the dashboard walkthrough with screenshots, so read it alongside this post. What follows keeps his approach and adds what I needed to run it every day without leaving a proxy open on the network.

RAGaRenn is the LLM service of the Université de Rennes, run by Eskemm Numérique in the regional higher-education datacenter. It is built on Open WebUI, Ollama and vLLM, and the best-performing models come from the ILaaS federation.

## What changes compared to the original tutorial

| Topic | Original tutorial | This version | Why |
|---|---|---|---|
| Network exposure | `9router --no-browser` listens on `0.0.0.0` | Bound to `127.0.0.1` | Without it, the dashboard and the proxy are reachable from the whole LAN (or a conference Wi-Fi) |
| Dashboard password | Default (`123456` when unset) | Random, generated once | The dashboard stores your RAGaRenn key |
| Proxy API key | Created, but not enforced (`REQUIRE_API_KEY=false` by default) | `REQUIRE_API_KEY=true` | Otherwise anyone who reaches the port uses your quota without a key |
| Key-signing secret | Public default (`API_KEY_SECRET`) | Random | The default HMAC secret is written in 9router's README |
| Secrets | `export R9_KEY=...` in the shell | Files in `~/.config/llm-keys/` (mode 600); keys pasted at a hidden prompt | No keys in shell history, scripts or environment of every process |
| Running 9router | A terminal left open | systemd user service, runs the server directly | Survives logout; the `9router` launcher detaches into a tray process when it has no terminal, which confuses systemd |
| Updates | 9router self-update check at start | Pinned; update with one `npm` command | Predictable, and no surprise restarts |
| Install | `npm install -g` (needs root with a system Node) | `npm install -g --prefix ~/.local` | No sudo |
| Context window | Not set: Claude Code assumes **1M tokens** for an unknown model | `CLAUDE_CODE_MAX_CONTEXT_TOKENS=131072` | Without it, auto-compaction never triggers and requests eventually fail |
| Prompt caching | Default | `CLAUDE_CODE_ATTRIBUTION_HEADER=0` | Keeps the system-prompt prefix stable for non-Anthropic backends |
| Background models | `ANTHROPIC_SMALL_FAST_MODEL` | `ANTHROPIC_DEFAULT_HAIKU_MODEL` + `CLAUDE_CODE_SUBAGENT_MODEL` | The first is [deprecated](https://code.claude.com/docs/en/env-vars); sub-agents would otherwise ask for a Claude model the proxy doesn't have |
| Configuration | Dashboard clicks | Dashboard **or** a script using 9router's own API | Reproducible |
| Key rotation | Re-enter the key in two places | `ragarenn-set-key`: paste once, it checks the key, saves it, and updates 9router | Keys expire or get regenerated |
| OpenCode | Not covered | Direct connection, no proxy, with permission rules | OpenCode speaks RAGaRenn's API natively |

## Which key, which URL

RAGaRenn has two kinds of API key, and each works on its own URL ([FAQ](https://projet-air.univ-rennes.fr/faq-ragarenn), "Développeur : clé API"). Using a key on the other URL gives `401 Invalid API key … token_not_found_in_db`, which is easy to mistake for a revoked key.

| Key | Where you get it | Base URL |
|---|---|---|
| Instance key | RAGaRenn web portal → user menu → Settings → Account → API key | `https://sso-chat.ragarenn.univ-rennes.fr/api` (ESR instance; the same as `https://ragarenn.eskemm-numerique.fr/sso/ch@t/api`) |
| Individual key | Staff of the Université de Rennes and IRISA, [request page](https://www.ilaas.fr/demande-de-cles-individuelles-ragarenn/) (valid 30 days) | `https://ragarenn.univ-rennes.fr/gateway/v1` |

The examples below use the instance key. With an individual key, change the base URL; the model list is also different.

## 1. Store the key

One file per key, readable only by you. Run this, paste the key (nothing is displayed), press Enter:

```bash
mkdir -p ~/.config/llm-keys && chmod 700 ~/.config/llm-keys
read -rsp 'RAGaRenn key: ' k && printf %s "$k" > ~/.config/llm-keys/ragarenn \
  && chmod 600 ~/.config/llm-keys/ragarenn; unset k; echo
```

List the models your key gives you (this reads the key from the file, so it never appears in your history):

```bash
curl -s https://sso-chat.ragarenn.univ-rennes.fr/api/models \
  -H "Authorization: Bearer $(cat ~/.config/llm-keys/ragarenn)" \
  | jq -r '.data[] | select(.preset != true) | .id'
```

In December 2026 my instance key gave `ilaas/mistral-small-4-119b`, `ilaas/qwen-3.8-27b`, `ilaas/gemma-4-31b`, Llama 3.3 70B, Mistral Small 3.2 24B and a few smaller ones. Only the two most-used models run outside 7:00–19:00, Monday to Saturday.

## 2. OpenCode: direct, no proxy

[OpenCode](https://opencode.ai) is an open-source terminal agent much like Claude Code. It speaks the OpenAI chat API, so it connects to RAGaRenn directly. Install it (Homebrew on Linux shown):

```bash
brew install opencode
```

Then add RAGaRenn to `~/.config/opencode/opencode.json`. This is the OpenCode 2.x format (`providers`, `permissions`); the [RAGaRenn FAQ](https://projet-air.univ-rennes.fr/faq-ragarenn) shows the older 1.x format, which 2.x still converts on load:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ragarenn/ilaas/mistral-small-4-119b",
  "share": "disabled",
  "update": "notify",
  "providers": {
    "ragarenn": {
      "name": "RAGaRenn",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://sso-chat.ragarenn.univ-rennes.fr/api",
        "apiKey": "{file:~/.config/llm-keys/ragarenn}"
      },
      "models": {
        "ilaas/mistral-small-4-119b": { "capabilities": { "tools": true }, "limit": { "context": 131072, "output": 8192 } },
        "ilaas/qwen-3.8-27b":        { "capabilities": { "tools": true }, "limit": { "context": 131072, "output": 8192 } },
        "ilaas/gemma-4-31b":         { "capabilities": { "tools": true }, "limit": { "context": 131072, "output": 8192 } }
      }
    }
  },
  "policies": [
    { "action": "provider.use", "resource": "*", "effect": "allow" },
    { "action": "provider.use", "resource": "opencode", "effect": "deny" }
  ],
  "permissions": [
    { "action": "edit",               "resource": "*", "effect": "ask" },
    { "action": "shell",              "resource": "*", "effect": "ask" },
    { "action": "external_directory", "resource": "*", "effect": "ask" },
    { "action": "webfetch",           "resource": "*", "effect": "ask" },

    { "action": "shell", "resource": "ls *",         "effect": "allow" },
    { "action": "shell", "resource": "cat *",        "effect": "allow" },
    { "action": "shell", "resource": "grep *",       "effect": "allow" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *",   "effect": "allow" },
    { "action": "shell", "resource": "git log *",    "effect": "allow" },

    { "action": "shell", "resource": "*>*",             "effect": "ask" },
    { "action": "shell", "resource": "find *-delete*",  "effect": "ask" },
    { "action": "shell", "resource": "find *-exec*",    "effect": "ask" },

    { "action": "read",  "resource": "*.env",                  "effect": "deny" },
    { "action": "read",  "resource": "~/.ssh/*",               "effect": "deny" },
    { "action": "read",  "resource": "~/.config/llm-keys/*",   "effect": "deny" },
    { "action": "shell", "resource": "*llm-keys*",             "effect": "deny" },
    { "action": "shell", "resource": "*.ssh*",                 "effect": "deny" },
    { "action": "shell", "resource": "rm -* /*",               "effect": "deny" },
    { "action": "shell", "resource": "rm -* ~*",               "effect": "deny" },
    { "action": "shell", "resource": "rm -* ?",                "effect": "deny" },
    { "action": "shell", "resource": "dd *",                   "effect": "deny" },
    { "action": "shell", "resource": "mkfs*",                  "effect": "deny" },
    { "action": "shell", "resource": "sudo *",                 "effect": "deny" },
    { "action": "shell", "resource": "sh",                     "effect": "deny" },
    { "action": "shell", "resource": "bash",                   "effect": "deny" },
    { "action": "shell", "resource": "git push *--force*",     "effect": "deny" },
    { "action": "shell", "resource": "git reset *--hard*",     "effect": "deny" }
  ]
}
```

Notes on this configuration:

- **The key stays in its file.** `{file:…}` reads it at start-up. A missing file silently becomes an empty key, so a 401 usually means the path is wrong.
- **Declare the context limit.** Without `limit`, OpenCode assumes 200k tokens for a custom model.
- **The `opencode` provider is denied.** OpenCode ships free cloud models; this keeps a mistyped model name from sending your files to a third party. `share: disabled` turns off session sharing.
- **Rule order matters: the last matching rule wins.** The order is therefore: ask for everything, allow read-only commands, ask again for redirections and `find -delete/-exec`, then hard denies. Shell commands are split at pipes, `&&` and `;`, and each part is checked, so denying a bare `sh` or `bash` blocks `curl … | sh`. `rm -* ?` catches `rm -rf /`, `~`, `.` and `*`.
- **This is a guard, not a sandbox.** OpenCode's own [SECURITY.md](https://github.com/anomalyco/opencode/blob/v2.5.1/SECURITY.md) says so. Wrappers such as `bash -c '…'`, `python -c` or a script are only *asked*, never inspected, so read those prompts. Answer "once" rather than "always": "always" on `echo x > f` saves `echo *`. Never run with `--auto`, which approves every ask. The RAGaRenn FAQ itself recommends an isolated environment (a container or VM) for coding agents.
- **OpenCode also reads Claude's files.** It loads `CLAUDE.md` when a project has no `AGENTS.md`, and it auto-loads `~/.claude/skills`. Add `{ "action": "skill", "resource": "*", "effect": "deny" }` if your Claude skills don't make sense for other models.

Check the configuration, then start a session:

```bash
opencode debug config                     # parses and shows the merged config
cd my-project && opencode                 # Shift+Tab switches build/plan, /models (Ctrl+X m) switches model
opencode run -m ragarenn/ilaas/mistral-small-4-119b "Summarise README.md"   # one-shot with a chosen model
```

## 3. Claude Code: through a hardened 9router

Claude Code speaks the Anthropic Messages API (`/v1/messages`); RAGaRenn speaks the OpenAI chat API. [9router](https://github.com/decolua/9router) (MIT) translates between the two, as in Corentin's tutorial:

```text
Claude Code -> /v1/messages -> 9router (127.0.0.1:20128) -> /chat/completions -> RAGaRenn
```

### Install, without sudo

9router needs Node.js (`brew install node`, or your distribution's package). Install it into your home directory:

```bash
npm install -g --prefix ~/.local 9router     # puts 9router in ~/.local/bin
```

### Secrets: one private environment file

```bash
umask 077
printf 'INITIAL_PASSWORD=%s\nREQUIRE_API_KEY=true\nAPI_KEY_SECRET=%s\n' \
  "$(openssl rand -hex 12)" "$(openssl rand -hex 24)" > ~/.config/llm-keys/9router.env
```

- **`INITIAL_PASSWORD`** is the dashboard password; read it with `grep PASSWORD ~/.config/llm-keys/9router.env`.
- **`REQUIRE_API_KEY=true`** makes the proxy refuse requests without a 9router key.
- **`API_KEY_SECRET`** replaces the public default used to sign those keys.

### Run it as a user service, on localhost only

The `9router` command is a launcher: it starts the real server and, without a terminal, detaches into a tray process. Under systemd, run the server directly. Save this as `~/.config/systemd/user/9router.service`, adjusting the `node` path (`command -v node`):

```ini
[Unit]
Description=9router LLM proxy (localhost:20128)
After=network-online.target

[Service]
Type=simple
WorkingDirectory=%h/.local/lib/node_modules/9router/app
EnvironmentFile=%h/.config/llm-keys/9router.env
Environment=PORT=20128 HOSTNAME=127.0.0.1
ExecStart=/home/linuxbrew/.linuxbrew/bin/node --max-old-space-size=2048 custom-server.js
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload && systemctl --user enable --now 9router
curl -s http://127.0.0.1:20128/api/health      # {"ok":true}
ss -ltn | grep 20128                           # must show 127.0.0.1:20128, not 0.0.0.0 or *
```

Data, including the RAGaRenn key you give it, lives in `~/.9router/db/data.sqlite`. Keep cloud sync and the tunnel off (both are off by default).

### Configure the provider

**With the dashboard.** Follow steps 2, 4 and 5 of [Corentin's tutorial](https://gitlab.aqmo.org/public-rudi/ragarenn/claude-code-9router-ragarenn), with two differences:

- **Address:** open `http://127.0.0.1:20128/dashboard` and log in with the password above.
- **Base URL:** use the one that matches your key (see the table at the top), with prefix `ragarenn` and API type Chat Completions.

Save the 9router endpoint key it gives you without displaying it:

```bash
read -rsp '9router endpoint key: ' k && printf %s "$k" > ~/.config/llm-keys/9router-endpoint \
  && chmod 600 ~/.config/llm-keys/9router-endpoint; unset k; echo
```

**Or with a script**, through the same API the dashboard uses (9router 0.6.5). It reads both keys from their files and prints none of them:

```bash
python3 - <<'PY'
import json, os, urllib.request, http.cookiejar
H = os.path.expanduser
env = dict(l.split("=", 1) for l in open(H("~/.config/llm-keys/9router.env")).read().split())
op = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(http.cookiejar.CookieJar()))
def call(path, body):
    req = urllib.request.Request("http://127.0.0.1:20128" + path, json.dumps(body).encode(),
                                 {"Content-Type": "application/json"})
    return json.loads(op.open(req, timeout=60).read())
call("/api/auth/login", {"password": env["INITIAL_PASSWORD"]})
node = call("/api/provider-nodes", {"name": "Ragarenn", "prefix": "ragarenn", "apiType": "chat",
            "baseUrl": "https://sso-chat.ragarenn.univ-rennes.fr/api"})["node"]
call("/api/providers", {"provider": node["id"], "name": "ragarenn-prod", "priority": 1,
     "apiKey": open(H("~/.config/llm-keys/ragarenn")).read().strip(),
     "defaultModel": "ilaas/mistral-small-4-119b"})
key = call("/api/keys", {"name": "claude-code"})["key"]
p = H("~/.config/llm-keys/9router-endpoint"); open(p, "w").write(key); os.chmod(p, 0o600)
print("provider, connection and endpoint key created")
PY
```

Test it. The first request must be refused (401), the second must answer:

```bash
K=$(cat ~/.config/llm-keys/9router-endpoint)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:20128/v1/messages \
  -H 'Content-Type: application/json' -d '{}'
curl -s http://127.0.0.1:20128/v1/messages -H "x-api-key: $K" \
  -H 'anthropic-version: 2023-06-01' -H 'Content-Type: application/json' \
  -d '{"model":"ragarenn/ilaas/mistral-small-4-119b","max_tokens":20,"messages":[{"role":"user","content":"Réponds juste : OK"}]}'
```

### Launcher: `claude-ragarenn`

The environment variables only live inside this launcher, so your normal `claude` keeps using your Anthropic account. Save it as `~/.local/bin/claude-ragarenn` and make it executable:

```bash
#!/bin/bash
# claude-ragarenn [-m MODEL] [claude options...]: Claude Code on a RAGaRenn model via local 9router.
set -euo pipefail
model="ilaas/mistral-small-4-119b"
if [ "${1:-}" = "-m" ]; then model="$2"; shift 2; fi
curl -sf -o /dev/null http://127.0.0.1:20128/api/health \
  || { echo "9router is not running: systemctl --user start 9router" >&2; exit 1; }
export ANTHROPIC_BASE_URL="http://127.0.0.1:20128"
export ANTHROPIC_AUTH_TOKEN="$(cat ~/.config/llm-keys/9router-endpoint)"
export ANTHROPIC_MODEL="ragarenn/$model"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="$ANTHROPIC_MODEL"   # background tasks
export CLAUDE_CODE_SUBAGENT_MODEL="$ANTHROPIC_MODEL"      # sub-agents
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
export CLAUDE_CODE_ATTRIBUTION_HEADER=0                   # stable prompt prefix off Anthropic's API
export CLAUDE_CODE_MAX_CONTEXT_TOKENS="${CLAUDE_CODE_MAX_CONTEXT_TOKENS:-131072}"
echo "→ Claude Code via 9router → RAGaRenn: $model" >&2
exec claude "$@"
```

```bash
cd my-project && claude-ragarenn                    # default model
claude-ragarenn -m ilaas/gemma-4-31b                # another one
```

What the variables do:

- **`CLAUDE_CODE_MAX_CONTEXT_TOKENS`.** Claude Code doesn't know these model names, so it assumes a 1M-token window and warns about it at start-up. Auto-compaction would then never trigger before RAGaRenn rejects an over-long conversation. 131072 is a safe guess: RAGaRenn doesn't publish its per-model limits. See [Correct the window for a gateway or custom model ID](https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id).
- **`CLAUDE_CODE_ATTRIBUTION_HEADER=0`** removes a block at the start of the system prompt that carries the client version and a prompt fingerprint. On Anthropic's own API it makes no difference. On other backends that block is plain prompt text, and dropping it keeps the prefix identical between requests, which is what prompt caching relies on.
- **The model for background tasks.** Set it with `ANTHROPIC_DEFAULT_HAIKU_MODEL`; `ANTHROPIC_SMALL_FAST_MODEL` is deprecated. Without it, background tasks and sub-agents ask the proxy for a Claude model it doesn't have.

Expect a first answer in about 8 seconds. Claude Code's system prompt is large (tens of thousands of tokens), and later turns reuse what the backend has cached.

## Rotating the key

RAGaRenn keys get regenerated: individual keys every 30 days, instance keys whenever you click the button. With 9router there are two copies to update, the file and the 9router connection. `ragarenn-set-key` does both: you paste once at a hidden prompt, and it checks the key against RAGaRenn before replacing anything. Save it as `~/.local/bin/ragarenn-set-key`:

```bash
#!/bin/bash
# ragarenn-set-key: paste a new RAGaRenn key; checks it, saves it, updates the 9router connection.
set -euo pipefail; umask 077
BASE="https://sso-chat.ragarenn.univ-rennes.fr/api"
KEYFILE="$HOME/.config/llm-keys/ragarenn"
read -rsp "Paste the new RAGaRenn API key (hidden), then Enter: " key; echo
key="${key//[[:space:]]/}"; [ -n "$key" ] || exit 1
code=$(printf 'header = "Authorization: Bearer %s"\n' "$key" \
       | curl -s -o /dev/null -w '%{http_code}' --max-time 30 -K - "$BASE/models")
[ "$code" = 200 ] || { echo "RAGaRenn refused the key (HTTP $code). Nothing changed." >&2; exit 1; }
[ -f "$KEYFILE" ] && mv -f "$KEYFILE" "$KEYFILE.old"
printf %s "$key" > "$KEYFILE"; chmod 600 "$KEYFILE"; echo "Saved to $KEYFILE"
curl -sf -o /dev/null http://127.0.0.1:20128/api/health \
  || { echo "9router not running: its copy was not updated." >&2; exit 0; }
KEY="$key" python3 - <<'PY'
import json, os, urllib.request, http.cookiejar
env = dict(l.split("=", 1) for l in open(os.path.expanduser("~/.config/llm-keys/9router.env")).read().split())
op = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(http.cookiejar.CookieJar()))
def call(path, body=None, method="GET"):
    req = urllib.request.Request("http://127.0.0.1:20128" + path,
        json.dumps(body).encode() if body is not None else None, {"Content-Type": "application/json"}, method=method)
    return json.loads(op.open(req, timeout=30).read() or b"{}")
call("/api/auth/login", {"password": env["INITIAL_PASSWORD"]}, "POST")
conn = [c for c in call("/api/providers")["connections"] if c["name"] == "ragarenn-prod"][0]
call(f"/api/providers/{conn['id']}", {"apiKey": os.environ["KEY"]}, "PUT")
print("9router connection updated")
PY
```

The key goes to `curl` through a config read on standard input (`-K -`), not as a command-line argument, so other users can't see it in the process list. OpenCode reads the file at start-up, so restart running sessions after a rotation.

## Limits

- **The model is still Gemma, Mistral or Qwen.** Claude Code brings its tools and workflow, not Claude's judgement. In my tests, tool calls worked with Mistral Small 4 and Gemma 4. On a small task (fix a buggy duration parser until 11 tests pass), `claude-ragarenn` with Mistral Small 4 finished in 16 seconds; the same task took 4 to 5 minutes with local 35B and 95B MoE models on a laptop iGPU. Expect more mistakes than with Anthropic's models on long or subtle tasks, and keep the permission prompts on.
- **Where the data goes.** Prompts go to RAGaRenn, hosted by Eskemm Numérique in Brittany: fine for research code, not for very sensitive material. The web portal keeps conversation history; ask the team about API logging if it matters. Applications that process personal data need the university's data protection officer to validate them.
- **Opening hours.** Only the two most-used models run outside 7:00–19:00, Monday to Saturday.
- **Token accounting in 9router.** The Anthropic route reported about 2,000 more input tokens than a direct call for a one-line prompt. It is likely 9router's own estimate or added scaffolding; I haven't tracked it down.
- **Heavy agentic use** loads a shared service: the RAGaRenn team asks to be told first (exp-ia at listes.univ-rennes.fr).

## Undo

```bash
systemctl --user disable --now 9router
rm ~/.config/systemd/user/9router.service ~/.local/bin/claude-ragarenn ~/.local/bin/ragarenn-set-key
npm uninstall -g --prefix ~/.local 9router
mv ~/.9router ~/.9router.old      # holds the RAGaRenn key: delete it once you're sure
```

Thanks to Corentin Val for the original tutorial and its screenshots.
