<img src="assets/logo.png" alt="VRAMfarm" width="96" align="right">

# VRAMfarm

**Rent the VRAM your model needs. Not a gigabyte more.**

[VRAMfarm](https://vramfarm.com) is per-minute GPU rental for AI in Europe, billed in euros.
Tell it what you want to run — images with SDXL or Flux, video, chat and LLMs, voice, or training —
and it shows the cheapest GPU the job fits on: RTX 3060 up to B200, 10 to 192 GB of VRAM.

- Pay by the minute from a prepaid balance, card or SEPA, VAT shown at checkout
- One-click templates: ComfyUI, private chatbot (Ollama + Open WebUI), vLLM API, text-to-speech, PyTorch / Jupyter / SSH
- An API and an MCP server so AI agents can rent and stop GPUs themselves

## Open source

| Repository | What's inside |
|---|---|
| [gpu-vram-requirements](https://github.com/vramfarm/gpu-vram-requirements) | How much VRAM popular AI models need, a GPU spec table and a "will it fit?" calculator (CLI + web page) |
| [comfyui-workflows](https://github.com/vramfarm/comfyui-workflows) | ComfyUI workflows and setup scripts for Flux, SDXL, Qwen-Image, Wan 2.2, chat, vLLM and TTS on any NVIDIA box |
| [vramfarm-mcp](https://github.com/vramfarm/vramfarm-mcp) | MCP server docs: let Claude, Cursor or any agent pick, launch and stop a GPU |

## Links

- Website: https://vramfarm.com
- MCP docs: https://vramfarm.com/en/docs/mcp/
- Blog: https://vramfarm.com/en/blog/
