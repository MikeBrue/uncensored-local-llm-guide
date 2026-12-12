# Run an uncensored local LLM for coding and engineering

A step-by-step guide to running a text-only, uncensored ("abliterated") open model on your own computer, for coding, engineering, circuit design, PCB/board design and sensor design. Everything runs locally: your prompts and files stay on your machine. Checked December 11, 2026.

## Quick start

1. Install [Ollama](https://ollama.com/download).
   - Windows (PowerShell): `irm https://ollama.com/install.ps1 | iex`
   - macOS or Linux: `curl -fsSL https://ollama.com/install.sh | sh`
2. Download the model that fits your graphics card (see the table below). For a 24 GB GPU:

   ```bash
   ollama pull huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
   ```

3. Chat with it in the terminal:

   ```bash
   ollama run huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
   ```

4. Optional: add a browser chat window ([Open WebUI](https://docs.openwebui.com/getting-started/quick-start/)) or connect your code editor ([Continue](https://docs.continue.dev/customize/model-providers/top-level/ollama) for VS Code, or [Aider](https://aider.chat/docs/llms/ollama.html) in the terminal).

## Pick a model by GPU memory

Sizes are the download sizes listed on each model's Ollama tags page. Leave some memory free for the context (the conversation and code the model holds at once).

| Your hardware | Recommended model (Ollama command) | Download size |
|---|---|---|
| 8 GB GPU | `ollama pull huihui_ai/qwen3.5-abliterated:9b` | 6.6 GB |
| 12 GB GPU | `ollama pull huihui_ai/gemma-4-abliterated:12b` | 7.6 GB |
| 16 GB GPU | `ollama pull huihui_ai/Qwen3.8-abliterated:27b-q3_K` | 14 GB |
| 24 GB GPU | `ollama pull huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS` | 33 GB (most of the extra is a lookup table kept off the GPU) |
| 32 GB or more (GPU or Mac unified memory) | `ollama pull huihui_ai/Qwen4-abliterated:35b-a3b-UD-Q4_K_M` | 36 GB |
| No GPU (CPU only) | `ollama pull huihui_ai/qwen3.5-abliterated:9b`, or the Qwen4 tag above if you have 32 GB+ of RAM and patience | 6.6 GB / 33 GB |

Notes on the picks:

- **Qwen4 35B-A3B abliterated** ([Ollama](https://ollama.com/huihui_ai/Qwen4-abliterated), [Hugging Face GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF)) is the newest and strongest pick here for coding. It is a mixture-of-experts model with 35B total parameters but only 3B active per token, so it runs fast for its size. The base model, [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), came out in December 2026 and is built for coding and agent work. It also stores a large n-gram lookup table (about 11.5 GB in these files) that the runtime can read from disk instead of holding in GPU memory, which is why a 33 GB download fits on a 24 GB card. [Unsloth's Qwen4 guide](https://unsloth.ai/docs/models/qwen4) recommends `UD-IQ4_XS` for 24 GB devices. Because it is a mixture-of-experts model, it also stays usable when part of it spills into system RAM.
- **Qwen3.8 27B abliterated** ([Ollama](https://ollama.com/huihui_ai/Qwen3.8-abliterated), [Hugging Face GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF)) is a dense 27B model. On a 16 GB card, `27b-q3_K` (14 GB) leaves a little room for context; if it runs out of memory, try `27b-q2_K` (12 GB). On a 24 GB card, `27b-q4_K_M` (18 GB) is a good alternative to Qwen4 if you prefer a dense model.
- **Gemma 4 12B abliterated** ([Ollama](https://ollama.com/huihui_ai/gemma-4-abliterated), tag `12b`) fits a 12 GB card with room for context.
- **Qwen3.5 9B abliterated** ([Ollama](https://ollama.com/huihui_ai/qwen3.5-abliterated), tag `9b`) is the practical choice for 8 GB cards and CPU-only machines.
- Smaller quantizations (q3, q2, IQ2) use less memory but lose some quality. Prefer the largest quant that fits with room for context.
- These Qwen and Gemma builds can also read images, but they only produce text. Nothing here generates images.

About the rankings: the [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) scores open models on willingness to answer (UGI) and knowledge (NatInt). Its latest tests (late November 2026) predate the Qwen4 abliterated release, so Qwen4 is not ranked there yet. Among models that fit consumer GPUs, uncensored Gemma 4 26B-A4B and Gemma 4 31B builds scored near the top on NatInt.

## Setup

### 1. Install Ollama

Windows (PowerShell):

```powershell
irm https://ollama.com/install.ps1 | iex
```

macOS or Linux:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Check it:

```bash
ollama --version
```

Use a current Ollama release (v0.40.22 as of this writing). Qwen4 needs a recent version.

### 2. Download and run a model

```bash
ollama pull huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
ollama run huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
```

Swap in the tag from the table for your hardware. Type `/bye` to exit the chat.

### 3. Give it enough context

Ollama picks a default context length from your GPU memory: 4k tokens below 24 GiB, 32k for 24 to 48 GiB ([Ollama docs](https://docs.ollama.com/context-length)). 4k is too small for code files. Ollama recommends at least 64k tokens for coding tools. Set it before starting Ollama:

macOS or Linux:

```bash
OLLAMA_CONTEXT_LENGTH=32768 ollama serve
```

Windows (PowerShell), after quitting Ollama from the system tray:

```powershell
$env:OLLAMA_CONTEXT_LENGTH="32768"; ollama serve
```

On Windows you can instead set `OLLAMA_CONTEXT_LENGTH` as a user environment variable and restart Ollama. Then check where the model is running:

```bash
ollama ps
```

If the `PROCESSOR` column shows a CPU share, lower the context or pick a smaller quant so the model stays on the GPU.

### 4. Optional: a chat window in the browser (Open WebUI)

With [uv](https://docs.astral.sh/uv/) installed:

macOS or Linux:

```bash
DATA_DIR=~/.open-webui uvx --python 3.12 open-webui@latest serve
```

Windows (PowerShell):

```powershell
$env:DATA_DIR="C:\open-webui\data"; uvx --python 3.12 open-webui@latest serve
```

Open http://localhost:8080, create the local admin account, and pick your model. Open WebUI finds a local Ollama automatically. There is also an [Open WebUI desktop app](https://github.com/open-webui/desktop).

### 5. Optional: coding in your editor

**Continue (VS Code extension).** Install Continue from the VS Code Extensions view, open its `config.yaml`, and add your model ([Continue docs](https://docs.continue.dev/customize/model-providers/top-level/ollama)):

```yaml
name: Local config
version: 0.0.1
schema: v1
models:
  - name: Qwen4 abliterated (local)
    provider: ollama
    model: huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
```

If Continue reports that the model needs more memory, add `defaultCompletionOptions:` with `contextLength: 8192` under the model.

**Aider (terminal pair programmer).** Install it ([Aider docs](https://aider.chat/docs/llms/ollama.html)):

```bash
python -m pip install aider-install
aider-install
```

Then run it inside your project folder:

```bash
cd /path/to/your/project
aider --model ollama_chat/huihui_ai/Qwen4-abliterated:35b-a3b-UD-IQ4_XS
```

Other tools that talk to Ollama's OpenAI-compatible endpoint at `http://localhost:11434/v1` work too.

## Tips for engineering work

- **Uncensored does not mean smarter.** Abliteration removes the trained habit of refusing requests. It does not add knowledge, and it can cost a little quality.
- **Check every number against the datasheet.** Local models can invent or misremember part numbers, pinouts, register addresses, absolute maximum ratings and other datasheet values, and they state wrong answers confidently. Treat output as a first draft.
- **It won't lay out a PCB for you.** It can help with KiCad scripting (the Python API), reviewing a schematic or netlist you paste in, comparing parts, writing firmware, and working through calculations. Do the actual placement, routing and ERC/DRC checks in [KiCad](https://www.kicad.org/).
- **Simulate to verify.** Paste a SPICE netlist into [ngspice](https://ngspice.sourceforge.io/) or LTspice and compare the result with what the model predicted.
- **Ask it to show its work.** For calculations (filter values, resistor dividers, sensor scaling, timing), ask for the formula and units, then check the arithmetic yourself.
- **Paste the relevant datasheet text** into the prompt instead of relying on the model's memory. That needs the larger context from step 3.
- **Privacy.** With local models in Ollama, prompts and files are processed on your computer. Avoid Ollama cloud models (names ending in `:cloud`), which run on Ollama's servers.
- **Responsibility.** These models will answer things stock models refuse. You are responsible for how you use the output.

## Sources

- [Huihui Qwen4 35B-A3B abliterated (Ollama)](https://ollama.com/huihui_ai/Qwen4-abliterated)
- [Huihui Qwen4 35B-A3B abliterated GGUF (Hugging Face)](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF)
- [Qwen4-35B-A3B base model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Unsloth: Qwen4 35B-A3B, how to run locally](https://unsloth.ai/docs/models/qwen4)
- [Huihui Qwen3.8 27B abliterated (Ollama)](https://ollama.com/huihui_ai/Qwen3.8-abliterated)
- [Huihui Qwen3.5 abliterated (Ollama)](https://ollama.com/huihui_ai/qwen3.5-abliterated)
- [Huihui Gemma 4 abliterated (Ollama)](https://ollama.com/huihui_ai/gemma-4-abliterated)
- [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard)
- [Ollama download](https://ollama.com/download) and [context length docs](https://docs.ollama.com/context-length)
- [Open WebUI quick start](https://docs.openwebui.com/getting-started/quick-start/)
- [Continue: Ollama](https://docs.continue.dev/customize/model-providers/top-level/ollama)
- [Aider: Ollama](https://aider.chat/docs/llms/ollama.html)
