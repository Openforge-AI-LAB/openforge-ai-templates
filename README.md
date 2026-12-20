# OpenForge AI — Free Open-Source Tools & n8n Templates

> **Replace \$100+/mo SaaS subscriptions with free, self-hosted open-source tools and plug-and-play AI workflows.**

Welcome to the official companion repository for the **OpenForge AI** YouTube channel! Every tool, link, and downloadable **n8n** workflow featured in our videos lives right here — 100% free, no paywalls, no email gates.

⭐ **Star this repo** to bookmark new free workflows and open-source stacks dropped every week.

---

## Featured n8n Workflows (Free JSON Downloads)

Import any `.n8n.json` file directly into **n8n** (`Workflows → Import from File`). Works with **free local Ollama** (zero API bills) or any OpenAI-compatible API (OpenAI, Gemini, DeepSeek, OpenRouter).

| # | Workflow | What It Replaces | Highlights | Download |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Local AI Daily Tech Digest** | Paid curated tech newsletters | Pulls top Hacker News stories every 24h → summarizes privately via local Ollama (`qwen2.5:3b`) or OpenAI-compatible API → outputs clean Markdown + optional Discord/Slack webhook push | [local-ai-daily-digest.n8n.json](./workflows/01-local-ai-daily-digest/local-ai-daily-digest.n8n.json) |
| **02** | **7-Day AI Content Factory** | \$49/mo AI repurposing tools | 1 URL or transcript → X Thread + LinkedIn + Newsletter + 60s Video Script + 5-Slide Carousel + 7-Day Notion CSV; built-in Web Form with instant browser download | [content-factory-pro.n8n.json](./workflows/02-7day-ai-content-factory/content-factory-pro.n8n.json) |
| **03** | **Ollama + Open WebUI Webhook Bridge** | Paid AI API wrappers & gateways | Turns local Ollama or Open WebUI into a plug-and-play webhook API with private context injection, latency tracking & optional Discord logging | [ollama-openwebui-bridge.n8n.json](./workflows/03-ollama-openwebui-bridge/ollama-openwebui-bridge.n8n.json) |

---

## Episode Resource Index

| Episode | Topic | Featured Open-Source Tools | Guide |
| :--- | :--- | :--- | :--- |
| **EP 01** | **3 Free Open-Source Tools That Replace \$100/mo SaaS** | [n8n](https://github.com/n8n-io/n8n) · [Ollama](https://github.com/ollama/ollama) · [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) | [View EP 01 Stack](./episodes/ep01-replace-100-saas.md) |
| **EP 02** | **5 Free Open-Source Apps That Replace \$120/mo Subscriptions** | [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) · [Excalidraw](https://github.com/excalidraw/excalidraw) · [Penpot](https://github.com/penpot/penpot) · [Plane](https://github.com/makeplane/plane) · [Immich](https://github.com/immich-app/immich) | [View EP 02 Stack](./episodes/ep02-replace-120-workspace.md) |
| **EP 03** | **3 Free Local AI Tools That Replace \$99/mo Subscriptions** | [Open WebUI](https://github.com/open-webui/open-webui) · [Browser-Use](https://github.com/browser-use/browser-use) · [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | [View EP 03 Stack](./episodes/ep03-local-ai-stack.md) |
| **EP 05** | **Stop Letting AI Draw Boring Diagrams (Try Anatomy)** | [Anatomy](https://github.com/wheresryan22/anatomy) | [View EP 05 Guide](./episodes/ep05-anatomy-interactive-diagrams.md) |
| **EP 06** | **Stop Shipping Purple AI Slop (Try Impeccable)** | [Impeccable](https://github.com/pbakaus/impeccable) | [View EP 06 Guide](./episodes/ep06-impeccable-ai-slop-detector.md) |
| **EP 07** | **Ditch 953MB Headless Blender (Try Sculta)** | [Sculta](https://github.com/wrong-nebula/sculta) | [View EP 07 Guide](./episodes/ep07-sculta-rust-wasm-3d.md) |
| **EP 08** | **85K-Star Rust Photoshop Clone: Read This One Stat First** | [PhotoCraft](https://github.com/storytold/photocraft) | [View EP 08 Guide](./episodes/ep08-photocraft-rust-photoshop.md) |

---

## 2-Minute Local Zero-Cost Setup (n8n + Ollama)

Want to run every workflow in this repo for **\$0/month** on your own laptop?

1. **Install Ollama** (free local AI runtime):
   - Download from [ollama.com](https://ollama.com)
   - Pull a fast lightweight model:
     ```bash
     ollama pull qwen2.5:3b
     ```
2. **Start n8n locally** (Node.js 20+ or Docker):
   ```bash
   npx n8n
   ```
   Open `http://localhost:5678` in your browser.
3. **Import a workflow**:
   - Click **Create Workflow → Menu (`...`) → Import from File** and pick any `.n8n.json` from `./workflows/`.
   - Want to use **OpenAI / Gemini / DeepSeek** instead of local Ollama? Just edit Node `0. AI & Output Config` — no hunting through 20 nodes.

---

## Contributing & Requests

Have an open-source tool or SaaS subscription you want replaced for free? Open a GitHub Issue with the tool name and we may feature it in an upcoming **OpenForge AI** video!

## License

All workflow templates and documentation in this repository are released under the [MIT License](./LICENSE). Referenced third-party open-source projects remain under their respective licenses.
