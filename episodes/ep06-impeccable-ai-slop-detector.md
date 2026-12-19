# EP 06: Impeccable — 63-Rule AI UI Slop Detector & 24 Agent Design Commands

Verified primary-source notes, live local Chromium CLI scan results, and honest limits from **OpenForge AI — EP 06** (hosted by Kira).

> Every catch below was checked directly against the cloned repository's `README.md` (`v4.13.16`, commit `28f5b646621cecfd9b632d0064ca1f1bd9cb5076`) and local `npx impeccable detect` runs.

---

## Impeccable — Stop Shipping Purple AI Slop (Kira Rating: 9.4/10)
- **What It Replaces**: Generic AI-generated purple-gradient templates & manual UI slop audits
- **Docs**: https://impeccable.style/docs
- **GitHub**: https://github.com/pbakaus/impeccable (128.2K+ Stars)
- **License**: Apache-2.0 (`v4.13.16`)
- **Verified Commit SHA**: `28f5b646621cecfd9b632d0064ca1f1bd9cb5076`

### What We Tested Locally in Chromium (Zero LLM / Zero API Key)
1. **Rule inventory (`npx impeccable detect --list-rules`)**: Confirmed **`63` deterministic rules** covering AI slop tells and layout/accessibility quality issues.
2. **Generic AI-slop SaaS fixture (`slop.html`) scanned over localhost**: Returned **`29` anti-patterns found (+1 advisory), exit code `2`** — catching `ai-color-palette`, `gradient-text`, `icon-tile-stack`, `nested-cards`, `low-contrast`, `skipped-heading`, `tiny-text`, and `undersized-ui-text`.
3. **Redesigned fixture (`polished.html`)**: On our first draft, the detector caught `cream-palette` and `italic-serif-display`. After switching to a deliberate non-cream high-contrast sans palette, the live URL scan passed at **`0` anti-patterns found (exit code `0`)**.

### 24 Built-In Agent Design Commands
- **Steer**: `bolder`, `quieter`, `distill`, `colorize`, `typeset`, `layout`, `animate`, `delight`, `overdrive`
- **Review**: `critique` (scored UX review), `audit` (P0–P3 technical quality report)
- **Finish**: `polish`, `harden`, `clarify`, `adapt`, `optimize`, `onboard`
- **Live iterate & setup**: `live`, `generate`, `shape`, `init`, `document`, `pin`, `doctor`

### Real Catches to Know First (Verified in `README.md`)
1. **Source vs URL Scans**: Source files like JSX and TSX get the pattern rules only. Rules that need a rendered page, such as **low contrast and tiny text**, only run when you scan a live URL (`npx impeccable detect http://localhost:5173`).
2. **Hooks Run Outside Model Approval**: In Claude Code, installed command hooks run even when you deny the model's own commands, so the first edit can download the engine into `~/.impeccable/bin/`. Review hooks before unattended runs.
3. **Web-Only Detector & Hook**: The detector, `live` mode with its `generate` shortcut, and the edit hook stay web-only. Manual copy and the VS Code Copilot extension install the skill without the design hook.
4. **Catalog Telemetry Opt-Out**: Disable anonymous catalog telemetry anytime with `npx impeccable telemetry off`, or set `DO_NOT_TRACK=1` / `IMPECCABLE_OFFLINE=1`.

### Untested Boundaries (Honest Disclosure)
- Native iOS/Android audit mode, the Chrome extension visual overlay, and live Claude Code hook installation were verified from `README.md` rather than executed locally.

### Quick Start
```bash
# Install skills for your coding agents (no account needed)
npx impeccable install

# Scan a live local page with zero LLM and zero API key
npx impeccable detect http://localhost:5173
```

### Best Use Cases
- Auditing existing AI-generated landing pages or dashboards before shipping
- Enforcing contrast, typography, and spacing checks directly in CI (`--sarif`, `--github`, `--gitlab`)
