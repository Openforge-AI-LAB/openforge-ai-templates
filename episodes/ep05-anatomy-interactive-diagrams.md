# EP 05: Anatomy — Interactive SVG + WebGL Machine Diagrams for AI Agents

Verified primary-source notes, live local Chromium findings, and honest limits from **OpenForge AI — EP 05** (hosted by Kira).

> Every catch below was checked directly against the cloned repository's `README.md` (commit `1482e8469b0a9e0d8cc18ea2740a01423d29ae80`) and local Chromium demos.

---

## Anatomy — Turn Concepts Into Live Working Machines (Kira Rating: 9.2/10)
- **What It Replaces**: Static LLM box-and-arrow / Mermaid flowcharts
- **Official Site**: https://skills.wheresryan.sh/anatomy
- **GitHub**: https://github.com/wheresryan22/anatomy (31.8K+ Stars)
- **License**: MIT (zero runtime dependencies · Node.js 20.10+)
- **Verified Commit SHA**: `1482e8469b0a9e0d8cc18ea2740a01423d29ae80`

### What We Tested Locally in Chromium
1. **Raptor 2 Engine (`raptor-engine-light.html`)**: Hovering splits apart 11 shaded assemblies with a live 300-bar WebGL exhaust plume.
2. **Ripple Tank (`ripple-tank-light.html`)**: Interactive WebGL wave interference and caustics rendered smoothly inside Chromium.
3. **Turning Dial (`turning-dial-light.html`)**: Beta live 3D drag mode featuring a 90-part interactive mechanism with real-time re-shading.

### Real Catches to Know First (Verified in `README.md ## Limits`)
1. **Slow on Purpose**: A figure takes a long session. The Raptor build takes a few minutes, and a full 3D orbit audit takes **15 to 20 minutes for 30 parts** (not 5 seconds).
2. **Not a Chart Library**: There are no axes, series, or data plots. Numbers appear as live readouts driven by a model. It draws machines, instruments, tools, and furniture — not people or exact maps.
3. **3D Mode Is Beta**: Small 3D figures run at 60 fps, while the 380-part stress hand measured about **20 fps** at 1440 px wide and **13 to 15 fps** on a throttled phone profile.
4. **Shaders Need WebGL**: Without WebGL the SVG still reads, and under reduced motion every figure stays still.

### Quick Start
```bash
npx skills add wheresryan22/anatomy -g
```

### Best Use Cases
- Interactive technical documentation and architecture explainers
- Hardware, mechanism, and optical demos where hovering or dragging teaches faster than a static diagram
