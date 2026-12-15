# EP 03: 3 Free Local AI Tools — Real Catches & Safe Setup Notes

Verified primary-source notes, safe commands, and honest limits from **OpenForge AI — EP 03** (hosted by Kira).

> Every catch below was checked directly against each repository's `LICENSE`, `README.md`, and public documentation.

---

## 1. Open WebUI — Private Self-Hosted ChatGPT UI (Kira Rating: 9.0/10)
- **Replaces**: ChatGPT Plus ($20/mo)
- **Official Site**: https://openwebui.com
- **GitHub**: https://github.com/open-webui/open-webui (160K+ Stars)
- **License**: Custom Open WebUI License (left MIT — see [LICENSE](https://github.com/open-webui/open-webui/blob/main/LICENSE))
- **Real Catches to Know First**:
  1. **Clause 4 Branding Rule (>50 Users)**: Solo and small-team self-hosting is free, but removing or altering "Open WebUI" branding (white-labeling) for deployments over 50 end users in any rolling 30-day period requires an Enterprise license.
  2. **First-Visitor Admin Race on Port 3000**: Never expose port `3000` publicly on `0.0.0.0` before creating your own account — the first visitor to sign up claims admin. Always bind `127.0.0.1` first.
- **Safe Quick Start (No Docker Required)**:
  ```bash
  uvx --python 3.11 open-webui@latest serve --host 127.0.0.1
  ```
- **Safe Docker Alternative (Localhost-Bound)**:
  ```bash
  docker run -d -p 127.0.0.1:3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
  ```

---

## 2. Browser-Use — Open-Source AI Browser Agent (Kira Rating: 8.5/10)
- **Replaces**: Cloud Browser AI Agents ($30/mo)
- **Official Site**: https://browser-use.com
- **GitHub**: https://github.com/browser-use/browser-use (123K+ Stars · MIT)
- **Why It Stands Out**: Drives a real Chrome browser via CDP and a persistent Python REPL — adapts to live DOMs instead of snapping on brittle CSS selectors.
- **Real Catches to Know First**:
  1. **Cloud Login Default**: Out of the box, `Agent(...)` defaults to Browser Use Cloud and prompts `browser-use login`. Pass your own `llm=` (local Ollama or your own API) and set `BROWSER_USE_AUTO_LOGIN=false` for local/self-hosted runs.
  2. **DOM Token Burn & CAPTCHAs**: Every browser step sends large live DOM trees to your LLM, and public Cloudflare/anti-bot CAPTCHAs stall headless runs. Cap `max_steps` and focus on internal dashboards or authenticated workflows.
- **Safe Local Setup**:
  ```bash
  uv init --python 3.12 my-agent && cd my-agent
  uv add browser-use
  uv run playwright install chromium
  ```
  ```python
  import os
  os.environ["BROWSER_USE_AUTO_LOGIN"] = "false"
  # Pass your own llm= and always set max_steps=15 (or similar cap) on Agent.run()
  ```

---

## 3. AnythingLLM — All-in-One Offline Local RAG (Kira Rating: 8.8/10)
- **Replaces**: Cloud Private RAG Tools ($49/mo)
- **Official Site**: https://anythingllm.com
- **GitHub**: https://github.com/Mintplex-Labs/anything-llm (69K+ Stars · MIT)
- **Why It Stands Out**: True MIT license, 1-click desktop app bundling LanceDB + Ollama + AI agents for zero-cloud document chat.
- **Real Catches to Know First**:
  1. **Desktop vs Docker Split**: Per the official README, multi-user roles/permissions, custom white-labeling, and embeddable website chat widgets are **Docker version only** (not in the Desktop app).
  2. **Complex Tables & Scanned PDFs**: Native PDF text extraction flattens multi-column tables and returns blank pages on image-only scans unless you run OCR first.
- **Clean Offline RAG Workflow**:
  1. Download the Desktop App for Windows, macOS, or Linux at https://anythingllm.com and connect local Ollama.
  2. For scanned PDFs, run local OCR first (e.g., Stirling-PDF from EP 01).
  3. For table-heavy docs, export tables to clean Markdown or CSV before uploading into your workspace.
