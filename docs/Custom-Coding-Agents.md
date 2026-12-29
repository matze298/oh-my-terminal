# Choosing a coding model in Codex CLI and Pi

## Why add a second model?

Suppose a test fails after a dependency update. You need to find the first
failing assertion, reproduce it, then decide whether to change the code or
the test. A small model can find the assertion. Save the expensive review
for the point where two fixes pass the tests but change different behavior.

If **Luna High** usually gets the change right, keep it as your default.
Use DeepSeek for long searches and repeated test runs when you want to
save your ChatGPT allowance. Give Sol a small failing example when you
get stuck. Save Astra for a decision where a wrong answer would be costly.

### How to stretch a Plus allowance

For the same number of output tokens, OpenAI's [standard Codex credit rates](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)
are **12.5 credits per million** for Luna, **250** for Sol and **1,000**
for Astra. Those are paid credit rates. They don't tell you exactly how
many requests fit in your included allowance. Different models also use
different numbers of tokens to finish the same job.

Check `/status` before and after a few similar tasks. If a long session
uses too much of your limit, start a fresh one with the failing command,
the error and the relevant diff. Keep private code on an approved provider.

| What you're doing | Where I'd start | What to check yourself |
| --- | --- | --- |
| Sorting logs, finding callers, drafting a small test | GPT-6 Luna High | Confirm the file and line. Run the test against the old code. |
| Diagnosing a bug after Luna stalls | GPT-6.2 Sol Medium | Reproduce the failure first. Review the diff and run the affected tests. |
| Exploring a repo or getting a second opinion | DeepSeek V4.1 Flash Max | Give it the failing test in a fresh session. Compare its diagnosis with yours. |
| Deciding between risky fixes | GPT-6.3 Astra High | Ask which assumption would break each fix. Verify it before merging. |

If a model misses the bug, give it a smaller reproducer before increasing
the thinking budget. On your own project, compare **cost per accepted fix**
and minutes spent reviewing. Count retries and reverted patches too.

### Pareto frontier by thinking mode

The **Pareto frontier** connects the settings where no other option here
costs less for the same score or scores higher for the same or lower cost.
Look up and left for better value. The horizontal scale is logarithmic.

[Open the full-size graph](model-frontier.svg)\n\n![Cost versus Intelligence Index. Luna covers the cheapest tasks, Sol the middle and Astra the highest scores. Exact values follow.](model-frontier.svg)

Each cell gives **Intelligence Index points / average USD per task**.
Bold cells are on the frontier. A dash means no comparable result in this
snapshot. Follow the model links for the measurements.

| Model | Low | Medium | High | Xhigh | Max | Other |
| --- | --- | --- | --- | --- | --- | --- |
| [GPT-6 Luna](https://aistats.jonathanrreed.com/models/gpt-6-luna-medium) | **9 / $0.0048** | **16 / $0.05** | **19 / $0.11** | **21 / $0.16** | 24 / $0.27 | off 9 / $0.16 |
| [GPT-6.2 Sol](https://aistats.jonathanrreed.com/models/gpt-6-2-sol-medium) | **36 / $0.22** | **48 / $0.47** | **51 / $0.65** | **52 / $0.73** | **54 / $1.14** | — |
| [GPT-6.3 Astra](https://aistats.jonathanrreed.com/models/gpt-6-3-astra-high) | **39 / $0.41** | 54 / $1.20 | **58 / $2.39** | **59 / $3.37** | **61 / $8.06** | — |
| [DeepSeek V4.1 Flash 1214](https://aistats.jonathanrreed.com/models/deepseek-v4-1-flash-1214-high) | — | — | 36 / $0.96 | — | 38 / $0.97 | — |
| [Mistral 5 Flash](https://artificialanalysis.ai/models/mistral-5-0-flash) | — | — | — | — | 37 / $0.99 | — |
| [Kimi K3.1 Pro](https://aistats.jonathanrreed.com/models/kimi-k3-1-pro) | — | — | — | — | 43 / $4.59 | — |

Three comparisons matter when you choose a model.

- **Try Sol Low before Luna Max.** Sol scored 36 for $0.22. Luna scored
  24 for $0.27. Increasing effort on the cheaper model can cost more.
- **Check the whole task price.** [DeepSeek Max](https://artificialanalysis.ai/models/deepseek-v4-1-flash)
  averaged 235k output tokens per task at $1.20 per million.
  [Sol Medium](https://artificialanalysis.ai/models/gpt-6-2-sol) averaged
  16.8k at $10 per million. Including input and cache costs, DeepSeek
  cost $0.97 versus Sol's $0.47. An OpenRouter discount can change that.
- **Reserve Astra Max for a specific question.** Moving from High to Max
  added three points and $5.67 per task. If you need open weights,
  Kimi scored highest of the three open models here. DeepSeek and Mistral
  were close at about $1 each.

**Data as of 21 December 2026.** See the [Artificial Analysis comparison](https://artificialanalysis.ai/models). The [leaderboard](https://artificialanalysis.ai/leaderboards/models)
reports Intelligence Index v5.1 and weighted average API cost per benchmark
task. The linked AI Stats tables break out reasoning modes. The index covers
coding and other work. A score of 48 does not mean 48% of patches pass.
These costs include reasoning tokens and reflect benchmark usage, not your
subscription bill or a live OpenRouter quote. The frontier uses the rounded
values shown and ignores speed. [GPT-6 Sol](https://artificialanalysis.ai/models/gpt-6-sol)
lacks a comparable v5.1 score, so the table uses GPT-6.2 Sol.

### What DeepSeek costs through OpenRouter

The graph above uses benchmark costs. The $0.97 for [Flash 1214 Max](https://artificialanalysis.ai/models/deepseek-v4-1-flash)
uses DeepSeek's own pricing. To estimate your OpenRouter bill, use the
token counts in your activity log. The benchmark average alone doesn't
tell us which input tokens another provider would serve from cache.

Here is a separate example with **50 million input and 5 million output
tokens** across many requests. The last column assumes 45 million of those
input tokens are cached. Prices are USD per million tokens, before fees
and tax.

| [OpenRouter route](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214) | New input | Cached input | Output | Total at 90% cached |
| --- | ---: | ---: | ---: | ---: |
| Relace Prime | $0.02 | $0.014 | $0.10 | $1.23 |
| Sail Research | $0.09 | $0.0006 | $0.30 | $1.98 |
| Doubleword | $0.07 | $0.0049 | $0.32 | $2.17 |
| Prime Intellect | $0.12 | $0.0024 | $0.48 | $3.11 |

![DeepSeek Flash 1214 costs as cache reuse grows from zero to 90 percent. Relace Prime costs the least in this example.](deepseek-routing.svg)

For Relace Prime the calculation is `5 × 0.02 + 45 × 0.014 + 5 × 0.10 = $1.23`.
These are example endpoints on 21 December 2026. A model ID alone doesn't
select a specific provider. Check [Activity](https://openrouter.ai/activity)
for the actual route, cached tokens and cost. The OpenRouter request uses
separate billing and leaves your ChatGPT allowance available for later.

## Choose a setup

These steps run in Ubuntu, Debian or WSL without changing the installer.

- For **ChatGPT only**, follow steps 1 and 2. Add the reviewer in step 5 if useful.
- For **OpenRouter in Codex**, follow steps 1–4. Plain `codex` keeps your default.
- For **Pi**, follow steps 1 and 6.

Choose the **provider** for billing, the **model** for the work, and the
**agent** for a reusable set of instructions. A Codex reviewer inherits
its parent session's provider. To get a second model's opinion, start a
separate session with that model.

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

### Change the reasoning effort for one run

Use `/model` to see which models and effort levels your account offers.
To run Luna High for one session, use the following command.

```sh
codex -m gpt-6-luna -c 'model_reasoning_effort="high"' --sandbox read-only
```

If Luna stalls, try Sol Medium with the same test.

```sh
codex -m gpt-6.2-sol -c 'model_reasoning_effort="medium"' --sandbox read-only
```

Check `/status` before sending the prompt. Benchmark labels vary by provider.
Use a supported setting if the CLI rejects one.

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
  during the test to see memory placement and context length. See
  [Local Coding Models](Local-Coding-Models.md) for GPU setup, Qwen4
  memory requirements and a hands-on test in WSL.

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
