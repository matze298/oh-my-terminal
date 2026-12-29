# Run a local coding model on an 8 GB RTX 3070 laptop

Use a local model for jobs you can check quickly, such as finding the caller
of a function, writing a regression test or explaining a failing build.
Those requests use your laptop and leave your ChatGPT allowance available
for harder work.

This guide runs **Ollama and the coding agent together in Ubuntu on WSL 2**.
You can also use native Ubuntu and skip the Windows steps. Nothing here
requires changes to the terminal installer.

## 1. Pick a model before downloading it

Start with **Qwen3.5 9B**. Its 6.6 GB download leaves some room on the
GPU for the conversation and working memory. Check the actual split in
step 4. If you have 32 GB of system RAM, compare **Inkling 2 Mini** on
the same task. With 64 GB, try **Qwen4** for the most demanding work.

| System RAM | Ollama tag | Download | What to try |
| --- | --- | ---: | --- |
| 16 GB or more | [qwen3.5:4b-q4_K_M](https://ollama.com/library/qwen3.5/tags) | 3.3 GB | Fall back to this if the 9B model spends too much time on the CPU. |
| 16 GB or more | [qwen3.5:9b-q4_K_M](https://ollama.com/library/qwen3.5/tags) | 6.6 GB | Start here for interactive edits. |
| 24–32 GB | [gpt-oss:20b](https://ollama.com/library/gpt-oss:20b) | 14 GB | Try this if a smaller model struggles with Codex tool calls. |
| 32 GB or more | [inkling-2-mini:26b-a5b-iq4_NL](https://ollama.com/library/inkling-2-mini/tags) | 19 GB | Compare the quality of a longer fix against the 9B model. |
| 48–64 GB | [qwen4:35b-a3b-q4_K_M](https://ollama.com/library/qwen4/tags) | 37 GB | Try at 64 GB first. At 48 GB, close other apps and watch for swapping. |

These are starting points for an 8 GB GPU. The RAM column refers to the
whole laptop. File sizes exclude runtime memory. Windows, the display,
your editor and the model's context all need space. The last three models
will use system RAM and CPU time.

### Why does Qwen4 need so much memory?

[Qwen4's model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) lists a
35B model with 3B active parameters per token, plus 20B for n-gram
embeddings and 2B for multi-token prediction. Only some weights take part
in each step, but the machine still needs access to all the weights.
Ollama's four-bit build alone is larger than a 32 GB laptop's system RAM.

There are two reasons to test more than one model.

- **Quality.** On 29 December 2026, Artificial Analysis reported **24**
  for [Qwen4 at Xhigh](https://artificialanalysis.ai/models/qwen4-35b-a3b),
  **14** for the same model with reasoning off and **19** for
  [Inkling 2 Mini](https://artificialanalysis.ai/models/inkling-2-mini).
  The Intelligence Index v5.1.1 covers several kinds of work. These scores
  don't measure the quantized builds in the table or predict laptop speed.
- **Time to finish.** In [one nine-task test on an 8 GB RTX 5070 laptop](https://kingy.ai/blog/best-local-ai-models-8gb-vram/),
  Inkling scored 99.1/100 and averaged about 13 minutes per job. GPT-OSS
  scored 88.3 and took about 3 minutes. The test used different GGUF files
  and a newer GPU. Use step 5 to make the decision on your machine.

## 2. Check Windows and WSL memory

In **PowerShell**, confirm that your distribution uses version 2 and
check installed RAM.

```powershell
wsl --list --verbose
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB)
nvidia-smi
```

In **Ubuntu**, check the GPU, available RAM and free disk space.

```sh
nvidia-smi
free -h
df -h "$HOME"
```

If the GPU is missing, try `/usr/lib/wsl/lib/nvidia-smi`. Update the
Windows NVIDIA driver and run `wsl --update` in PowerShell if needed.
[WSL uses the Windows driver](https://docs.nvidia.com/cuda/wsl-user-guide/index.html).
Skip Linux display driver packages inside WSL.

[WSL defaults to half of Windows RAM](https://learn.microsoft.com/windows/wsl/wsl-config).
On a 64 GB laptop that gives Linux about 32 GB. For Qwen4, consider
raising the cap to 48 GB. On a 32 GB machine trying Inkling, try 24 GB.
Leave the default alone for the smaller models unless memory is tight.

In PowerShell, open `notepad "$HOME\.wslconfig"`. Merge the following
into the existing section. This example assumes **64 GB** of physical RAM.

```ini
[wsl2]
memory=48GB
```

Save work in **all** WSL distributions before running `wsl --shutdown`
in PowerShell. Reopen Ubuntu and check `free -h` again. The cap applies
to the WSL VM, including other workloads such as Docker.

## 3. Start one local server

Run the remaining commands in Ubuntu. If you already use Ollama on
Windows, quit it for this walkthrough. Windows and Linux keep separate
model downloads. Check for an existing Linux installation first.

```sh
command -v ollama
```

If missing, use the [Ollama Linux installer](https://docs.ollama.com/linux).

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

For a temporary setup, use two terminals. In **terminal A**, stop the
installer's background service if it's running and you are its only
user. If you already run a shared server, use a separate machine or
coordinate the restart first.

```sh
if systemctl is-active --quiet ollama; then
  sudo systemctl stop ollama
fi
export OLLAMA_HOST=127.0.0.1:11434
export OLLAMA_NO_CLOUD=1
export OLLAMA_CONTEXT_LENGTH=16384
export OLLAMA_NUM_PARALLEL=1
export OLLAMA_MAX_LOADED_MODELS=1
ollama serve
```

Keep this terminal open. This process stores models under your Linux user.
The system service usually has a separate model directory. Use the same
server for downloads and tests. If the port is busy, check
`ss -ltnp | grep 11434` before starting another copy.

The [Ollama settings](https://docs.ollama.com/faq) above keep the server on
loopback and disable Ollama cloud features. Downloads still need internet.
Agents, extensions and shell commands can use other network services.
For an offline check, disconnect after installing the tools and weights.

## 4. Load one model and check where it runs

In **terminal B**, set `model` to one tag from the table. Use this same
terminal for the rest of the guide.

```sh
export OLLAMA_HOST=127.0.0.1:11434
curl -fsS http://127.0.0.1:11434/api/version
model='qwen3.5:9b-q4_K_M'
ollama pull "$model"
ollama show "$model"
ollama run "$model" --verbose 'Write a Python function that removes duplicate lines while preserving order.'
ollama ps
```

- **PROCESSOR** shows how Ollama split the model. A CPU/GPU split is
  expected for Qwen4. If even the 4B model shows 100% CPU, check the
  driver and the startup log in terminal A.
- **CONTEXT** shows the actual token budget. We start at 16,384 to leave
  room for weights. [Ollama recommends 64K or more for agents](https://docs.ollama.com/context-length).
  Keep the first task small. Increase context only if you have headroom.
- **Swap** can make a loaded model unusable. Run `vmstat 1` in another
  terminal during generation. Sustained activity in the `si` and `so`
  columns suggests paging. Also check Windows memory and disk activity.

To switch models, stop the current one and repeat the load checks. On a 64 GB laptop, for example, try Qwen4 with the same prompt.

```sh
ollama stop "$model"
model='qwen4:35b-a3b-q4_K_M'
ollama pull "$model"
ollama run "$model" --verbose 'Write a Python function that removes duplicate lines while preserving order.'
ollama ps
```

## 5. Test an actual edit in Codex

Install the CLI as described in [Custom Coding Agents](Custom-Coding-Agents.md).
Create a new sample repo for each run. The test deliberately fails because
the function drops the first line.

```sh
demo=$(mktemp -d) && cd "$demo" && git init -q && (
  printf '%s\n' 'def unique(lines):' '    return lines[1:]' > unique.py
  printf '%s\n' 'from unique import unique' \
    'assert unique(["b", "a", "b", "c"]) == ["b", "a", "c"]' \
    'assert unique([]) == []' > check.py
  git add unique.py check.py
  git -c user.name=Demo -c user.email=demo@example.invalid commit -qm baseline
  python3 check.py
)
```

Check that you saw an AssertionError in the temporary repo before continuing.
Start the timer when you send the prompt. The
[local provider flags](https://docs.ollama.com/integrations/codex) apply
to this session only.

```sh
codex --oss --local-provider ollama -m "$model" \
  -c model_context_window=16384 -c model_auto_compact_token_limit=12000 \
  -c 'web_search="disabled"' --sandbox workspace-write --ask-for-approval on-request
```

> Run python3 check.py. Fix only unique.py so it keeps the first occurrence
> of each line in order. Run the check again and show me the diff.

Confirm the model with `/status`. Exit the agent, review the files, then
run an extra case the model hasn't seen.

```sh
git status --short
git diff HEAD -- unique.py check.py
python3 check.py
python3 -c 'from unique import unique; assert unique(["", "a", "", "a"]) == ["", "a"]'
```

Count the run as successful only if the model used tools, both checks
pass and it left the test unchanged. Ignore Python's `__pycache__`.
Compare elapsed time, retries and edits you had to make. Then use a
small bug from your own project to break a tie. A model that prints a
patch but never applies it hasn't completed the job.

## 6. Use Pi with the same server

For [Pi](Custom-Coding-Agents.md), merge this provider into
`~/.pi/agent/models.json`. Replace the ID with the exact tag shown by
`ollama list` if you picked a different model. The dummy key is for
[Pi's compatible endpoint](https://docs.pi.dev/latest/models).

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://127.0.0.1:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        {"id": "qwen3.5:9b-q4_K_M", "contextWindow": 16384, "maxTokens": 4096}
      ]
    }
  }
}
```

Repeat the first shell block in step 5 to make a fresh failing repo.
Run `mkdir -p .pi` there. Pi's [default compaction reserve](https://docs.pi.dev/latest/settings)
is as large as this context window. Put the following in `.pi/settings.json`.

```json
{
  "compaction": {"reserveTokens": 4096, "keepRecentTokens": 6000},
  "branchSummary": {"reserveTokens": 4096}
}
```

This tool list lets Pi edit files. Run the tests yourself after reviewing
the diff. To let Pi run commands too, add `bash` only in a trusted workspace.

```sh
pi --provider ollama --model "$model" --tools read,edit
```

> Read check.py and unique.py. Fix only unique.py so it keeps the first
> occurrence of each line in order. Explain the change.

Use the verification commands in step 5 after Pi exits.

## Stop or reset

Exit the agent and run `ollama stop "$model"` in terminal B. This frees
memory and keeps the download. Use `ollama rm "$model"` only if you want
to delete that local copy. Press Ctrl+C in terminal A to stop the server.
If you stopped a system service earlier, restore it with
`sudo systemctl start ollama`. Run plain `codex` to use your usual login.
