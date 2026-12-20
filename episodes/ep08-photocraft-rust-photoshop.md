# EP 08: PhotoCraft — Pure-Rust Open-Source Photoshop Reimplementation

Verified primary-source notes, live local zero-GPU CLI/MCP results, and honest limits from **OpenForge AI — EP 08** (hosted by Kira).

> Every catch below was checked directly against the official `README.md` (`v0.24.6`) and `docs/target-app-parity.md` in `storytold/photocraft`, paired with local headless tests on `photocraft-cli v0.23.1`.

---

## PhotoCraft — Don't Cancel Photoshop Yet (Kira Rating: 8.2/10)
- **What It Replaces**: Adobe Photoshop Single App (`$22.99/mo` annual billed monthly / `$263.88/yr` US official pricing) for casual/essentials edits and agent-driven image workflows
- **GitHub**: https://github.com/storytold/photocraft (85.1K+ Stars)
- **Website**: https://getartcraft.com/apps/photocraft
- **License**: MIT OR Apache-2.0 (`v0.24.6` · created 2026-09-30)

### What We Tested Locally (Zero GPU · `photocraft-cli v0.23.1 --no-gpu`)
- **Command registry count**: **`1,009`** engine commands (`75.8 ms`)
- **Headless multi-layer `.psd` creation** (`1024x768`, 5 layers: Background + Gradient Fill + Vibrance + Curves + Hue/Saturation): **`282.6 ms`** (`142.4 KB` `.psd`), verified via `photocraft-cli info` JSON layer tree
- **Headless edit on `2400x1500` public-domain artwork** (Vibrance + Curves adjustment layers to `.psd`): **`341.4 ms`**
- **Built-in stdio MCP server** (`photocraft-cli mcp --no-gpu`): live verified **`26` MCP tools** (`doc_new`, `doc_open`, `command_run`, `command_batch`, `doc_inspect`, `doc_export`, `ui_screenshot`, and more)
- **Official repo benchmarks cited from `README.md`**: `307/309` `psd-tools` round-trip test files preserved; `68/68` Photoshop toolbox tools present (Art History Brush partial); part of ArtCraft's pure-Rust **Crafting Apps** suite (`VectorCraft`, `FilmCraft`, `LightCraft`, `PdfCraft`, and more)

### Real Catches to Know First (Verified in `docs/target-app-parity.md` & `README.md`)
1. **Creator's Own Parity Scorecard (`~79%` Breadth vs `~45%` Pro-Ready)**: Official `docs/target-app-parity.md` rates feature breadth at `~79%`, essentials users at `~61%` (`55–67%`), mainstream practitioners at `~43%`, and full pro readiness at **`~45%`** (`40–50%`).
2. **Early Alpha & Heavy Issue Backlog**: Explicitly marked `Status: early alpha` with **`6,079` open issues** at review time. README verbatim note: *"it is not yet a Photoshop replacement for daily professional work... Every Photoshop menu item is wired to a command, but that measures wiring, not behaviour."*
3. **Missing Pro Ecosystem**: No Adobe plug-in compatibility, no Adobe generative AI tier, and PSD round-trip exchange with Photoshop is not yet beta-reliable.

### Untested Boundaries (Honest Disclosure)
- Local hands-on testing covered headless `photocraft-cli v0.23.1 --no-gpu` (`commands`, `run`, `info`, `convert`, and stdio `mcp` tool discovery).
- We did **not** locally benchmark the `photocraft-web-0.24.6.zip` WebAssembly build in WebGPU browsers, complex multi-gigabyte desktop GUI PSD round-trips with Photoshop, RAW color pipelines, or third-party Photoshop plugins.

### Quick Start
```bash
# Download desktop installer/portable or static WebAssembly build from GitHub Releases:
# https://github.com/storytold/photocraft/releases/latest

# Inspect available engine commands headlessly
photocraft-cli commands

# Run headless non-destructive adjustment layers and save a layered PSD
photocraft-cli run --no-gpu input.jpg --cmd layer.newAdjustmentLayer.vibrance --cmd layer.newAdjustmentLayer.curves --out graded.psd

# Start the built-in stdio MCP server for AI agents
photocraft-cli mcp --no-gpu
```

### Best Use Cases
- Free offline backup for quick layers, masks, adjustment layers, and PNG/JPG exports using familiar Photoshop shortcuts
- Programmatic / AI-agent image pipelines driven by CLI commands or the 26-tool MCP server
