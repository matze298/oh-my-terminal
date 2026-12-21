# Custom coding agents in Codex CLI and Pi

Keep your usual ChatGPT login, try DeepSeek through OpenRouter for one
session, and give Codex a reviewer you can reuse across projects. These are
manual steps for Ubuntu, Debian and WSL. The terminal installer changes
nothing here.

| Goal | Start here |
| --- | --- |
| Keep using ChatGPT and add a reviewer | Steps 1, 2 and 5 |
| Try a different model in Codex | Steps 1–4 |
| Switch between providers in Pi | Step 6 |

The **provider** handles inference and billing. The **model** generates the
response. A **custom agent** gives Codex a role and instructions for a task.
Choose the provider when starting Codex. The reviewer inherits that choice.

## 1. Prepare a small test project

On WSL, run everything in the Linux shell, including the npm installs. Use a
[current Node.js LTS](https://nodejs.org/en/download) with npm and Git.
For Pi, use Node.js 22.19 or newer. Check that the paths point to your Linux
installation.

```sh
command -v node npm git
node --version
npm --version
```

Use a disposable repo so you can test file access without sending private
code to a new provider. Keep this terminal open for the rest of the guide.

```sh
demo=$(mktemp -d)
cd "$demo" && git init -q
printf '%s\n' 'The release label is violet-42.' > RELEASE.txt
```

## 2. Check the default Codex login

```sh
npm install -g @openai/codex
codex --version
codex login status
```

If signed out, run `codex login` and choose **Sign in with ChatGPT** to use
your [plan allowance](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).
Skip the login if you only want OpenRouter.

```sh
codex --sandbox read-only
```

Run `/status` to check the model, then send this prompt.

> Read RELEASE.txt with a tool and report only the release label.

Expect a file read followed by `violet-42`. Exit with `/quit`. Repeat this
test after switching providers to check that tool calls work.

## 3. Add OpenRouter without changing your default

Create an [OpenRouter key](https://openrouter.ai/settings/keys) with a small
spending limit. OpenRouter bills separately from ChatGPT. Hosted models can
receive prompts, file contents and tool output. Check provider policies
before using a work repo, and start a fresh session when changing providers.

Paste the key at the hidden prompt. This works in interactive zsh and Bash
and keeps the value out of shell history. Repeat in each new terminal.

```sh
printf 'OpenRouter key (hidden): '
IFS= read -rs OPENROUTER_API_KEY
printf '\n'
export OPENROUTER_API_KEY
```

Open your **user** config in an editor. If you set `CODEX_HOME`, use that
directory instead of `~/.codex` throughout.

```sh
mkdir -p ~/.codex
nano ~/.codex/config.toml
```

Append these tables once. If an OpenRouter entry already exists, edit it in
place. Use only one authentication method per provider. Keep your top-level
`model` and `model_provider` settings unchanged.

```toml
[model_providers.openrouter]
name = "OpenRouter"
base_url = "https://openrouter.ai/api/v1"
wire_api = "responses"

[model_providers.openrouter.auth]
command = "printenv"
args = ["OPENROUTER_API_KEY"]
```

Codex reads the key from the command's output and can fetch OpenRouter's
model catalog. Running that command yourself would display the secret.
See [Codex provider configuration](https://developers.openai.com/codex/config-advanced/)
and [OpenRouter's Codex guide](https://openrouter.ai/blog/tutorials/codex-cli-openrouter/).

## 4. Pick a model for one session

Start with [DeepSeek V4.1 Flash](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214).
Check the provider table for input, cache and output rates before running
a large task. A coding agent can make several requests per prompt.

```sh
codex -c 'model_provider="openrouter"' \
  -m deepseek/deepseek-v4.1-flash-1214 --sandbox read-only
```

Repeat the release-label test. Check [OpenRouter activity](https://openrouter.ai/activity)
for the model, upstream provider and charge. Exit and run plain `codex` to
return to your default. For edits in a trusted project, replace
`--sandbox read-only` with `--sandbox workspace-write --ask-for-approval on-request`
and review the diff.

### Alternatives

- **Free hosted model.** Try the following while [GLM 5.3 Free](https://openrouter.ai/z-ai/glm-5.3:free)
  is available. If rate limited, check the [free catalog](https://openrouter.ai/collections/free-models)
  for another tool-capable model. Confirm the full ID including `:free`.

```sh
codex -c 'model_provider="openrouter"' \
  -m 'z-ai/glm-5.3:free' --sandbox read-only
```

- **Local inference.** With [Ollama](https://docs.ollama.com/integrations/codex)
  installed and running in the same Linux environment, try a small model.
  The first pull downloads weights. Check `ollama ps` in a second terminal
  during the test to see memory placement and context length.

```sh
ollama pull qwen3.5:4b
codex --oss --local-provider ollama -m qwen3.5:4b --sandbox read-only
```

- **Other servers.** Codex also accepts `--oss --local-provider lmstudio`.
  For a custom URL, verify support for the Responses API and tool calls.
  For servers offering only Chat Completions, try [Pi's custom models](https://docs.pi.dev/latest/models).

## 5. Give Codex a reusable reviewer

Create a personal [custom subagent](https://developers.openai.com/codex/subagents/).
Use the project's `.codex/agents/` instead if you want to share a role with
teammates.

```sh
mkdir -p ~/.codex/agents
nano ~/.codex/agents/release_reviewer.toml
```

```toml
name = "release_reviewer"
description = "Check that release instructions agree with the release file."
developer_instructions = """
Read RELEASE.txt and README.md. Compare their release labels.
Report mismatches with file names, line numbers and a suggested correction.
If either file is missing, say which one. Do not edit files.
"""
```

The role inherits the parent provider and permissions. The instruction to
avoid edits describes its job. Use the parent sandbox to enforce read-only
access. From the disposable repo, add a deliberate mismatch and start a
fresh session with your preferred provider.

```sh
cd "${demo:?Run step 1 in this shell first}" &&
  printf '%s\n' 'Deploy violet-41.' > README.md &&
  codex --sandbox read-only
```

> Delegate the release check to release_reviewer. Wait for its result and summarize the discrepancy.

Check that Codex delegated the work and reported `README.md:1` as one
release behind `RELEASE.txt:1`. Delegation can use additional billed tokens.
To run the same check on DeepSeek, restart with the command in step 4.

## 6. Use Pi instead

Pi has built-in ChatGPT and OpenRouter sign-in. It uses its own settings,
so you can skip the Codex TOML. Start in the disposable repo from step 1.

```sh
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
pi --tools read,grep,find,ls
```

1. For a supported ChatGPT plan, enter `/login openai`, choose **Sign in with ChatGPT**
   and complete the browser flow. The older `/login openai-codex` option uses
   the plan's Codex limits. An OpenAI API key uses separate billing.
2. For OpenRouter, enter `/login openrouter` or use the exported key from step 3.
3. Enter `/model`, select the provider and model, and repeat the release-label test.
   Start a new session before sending unrelated work to another provider.

To go straight to DeepSeek in a fresh Pi session, run this from your shell.

```sh
pi --provider openrouter --model deepseek/deepseek-v4.1-flash-1214 \
  --tools read,grep,find,ls
```

The tool list limits Pi's built-in tools. Extensions and MCP servers may
provide additional access. Review those separately before opening a private
project. See [Pi setup](https://docs.pi.dev/latest/quickstart),
[subscriptions](https://docs.pi.dev/latest/subscriptions) and
[provider sign-in](https://docs.pi.dev/latest/providers).

## Troubleshooting and cleanup

| Symptom | What to check |
| --- | --- |
| Missing key or HTTP 401 | Run `test -n "$OPENROUTER_API_KEY" && echo set` in the launching shell. Repeat step 3 if empty. |
| Unknown model or HTTP 404 | Check the current model ID, account restrictions and the provider's Responses API support. |
| HTTP 429 | Check the provider's limits and retry later. Switching to a paid model can incur charges. |
| Agent describes a tool call without reading the file | Check the tool permissions and retry the small test with another tool-capable model. |
| WSL cannot reach Windows Ollama | Test `curl http://127.0.0.1:11434/api/tags`. Windows-hosted servers may need [WSL mirrored networking](https://learn.microsoft.com/windows/wsl/networking). |

To undo the setup, exit the agents, run `unset OPENROUTER_API_KEY` and
remove only the provider tables and reviewer file you added. Use Pi's
`/logout` for saved logins and revoke unused keys in OpenRouter. The demo
repo is disposable. Check its location with `pwd` before removing it.
