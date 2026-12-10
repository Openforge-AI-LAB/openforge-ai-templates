# EP 01: 3 Free Open-Source Tools That Replace \$100/mo SaaS

Links, GitHub repositories, and quick-start commands from **OpenForge AI — Episode 01** (and our companion YouTube Shorts).

---

## 1. n8n — Self-Hosted AI Workflow Engine
- **Replaces**: Zapier / Make per-task subscriptions (\$29–\$99+/mo)
- **Official Site**: https://n8n.io
- **GitHub**: https://github.com/n8n-io/n8n
- **Why it stands out**: Visual node-based automation canvas, 1,500+ integrations, native AI Agent nodes, and free self-hosting.
- **Free Starter Workflow**: Import [7-Day AI Content Factory](../workflows/02-7day-ai-content-factory/content-factory-pro.n8n.json) directly into n8n.

---

## 2. Ollama — Run Open AI Models Privately Locally
- **Replaces**: Recurring monthly LLM API bills & cloud data uploads
- **Official Site**: https://ollama.com
- **GitHub**: https://github.com/ollama/ollama
- **Why it stands out**: One-command local model setup, 100% offline privacy, and a drop-in OpenAI-compatible endpoint (`http://127.0.0.1:11434/v1/chat/completions`) that plugs straight into n8n.
- **Quick Start**:
  ```bash
  ollama pull qwen2.5:3b
  ```

---

## 3. Stirling-PDF — The #1 Open-Source PDF Suite
- **Replaces**: Adobe Acrobat Pro (\$20/mo) and sketchy online PDF upload sites
- **Official Site**: https://stirling.com
- **GitHub**: https://github.com/Stirling-Tools/Stirling-PDF
- **Why it stands out**: Merge, split, compress, sign, redact, convert, and run OCR completely offline on your own machine or Docker host.
- **Quick Start (Docker)**:
  ```bash
  docker run -d -p 8080:8080 frooodle/s-pdf:latest
  ```
