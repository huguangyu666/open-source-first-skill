<div align="right">
  <a href="README.md">简体中文</a> | <strong>English</strong>
</div>

<div align="center">

# Open-Source First (No-Reinventing-Wheels Skill)

**Full-Spectrum Anti-Wheel-Reinvention Protocol for AI Coding Agents**  
*Research & BOM First · Code, Assets & Data · Open-Source Ethics & Licensing · Three-Tier Defense*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/huguangyu666)
[![Support](https://img.shields.io/badge/Agent-Claude%20Code%20%7C%20DSH%20%7C%20Cursor-orange)](README.md)

</div>

---

## 📌 Mission Statement

In practical software engineering, **the most dangerous pitfall of AI Coding Agents is premature coding and the urge to hand-craft everything from scratch**.  
This happens not only in code (hand-writing drag-and-drop, virtual lists, raymarched shaders, or solo-building Slack clones), but just as frequently in **non-code assets and real-world data** — for example, when asked to build a realistic spaceflight simulator, an unconstrained Agent paints noisy `CanvasTexture` spheres instead of fetching real planet textures, stacks boxes into blocky spaceships instead of loading NASA 3D `.glb` models, scatters `Math.random()` dots instead of loading the HYG Star Catalog, and synthesizes harsh oscillator beeps instead of using CC0 audio.

**This skill equips Coding Agents (Claude Code, DeepSeek Harness, Cursor, Antigravity, etc.) with a full-spectrum [Code + Assets + Data] Research-First and Open-Source Priority protocol.**

---

## ⭐️ Rule #1: Research & Bill of Materials (BOM) Before Action

> **Premature action is the root of wasted tokens and brittle software. Never write implementation code before completing upfront research and asset decomposition.**

Before writing code, the Agent **must execute Dual-Track Research + BOM decomposition and sync findings upfront**:

```
                   [Development Request]
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 1. Internal Research                                     │
│ Inspect package.json / pyproject.toml / go.mod & tree    │
│ Clarify: Existing stack, versions, utilities & assets    │
└──────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 2. Bill of Materials (BOM) Decomposition                 │
│ For multi-module/visual/simulation tasks, audit 5 axes:  │
│ ① Libraries  ② Shaders/Algorithms  ③ Textures/HDRI/3D    │
│ ④ Real Datasets  ⑤ Audio/SFX & UI Fonts/Icons            │
└──────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 3. External Research                                     │
│ Search & verify gold-standard libraries, prior-art code, │
│ and login-free open asset/data sources + licenses        │
└──────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│ 4. Sync Findings with User                               │
│ Present status + BOM sourcing plan before coding         │
└──────────────────────────────────────────────────────────┘
```

### Concrete Contrast: Realistic Spaceflight Simulator
* ❌ **Brute-Force Scratch Generation**: Procedural noise spheres, box-geometry ships, random white-dot starfields, and unverified black hole shaders — burning tens of thousands of output tokens for plastic results.
* ✅ **Full-Spectrum Open-Source First**: Decompose BOM first — `Three.js` + `postprocessing` (Tier 1), open-source atmospheric scattering & black hole shaders (Tier 2A), localized Solar System Scope 2K planet textures, NASA 3D Resources `.glb` spacecraft, HYG Star Database, and NASA/Kenney CC0 SFX downloaded via CLI (Tier 2B), with full dual-track attribution.

---

## 🚦 Anti-Patterns Gate

Whenever the Agent is about to write any of the following, it must pause and search for open-source alternatives first:
- Drawing realistic planetary/material surfaces via `CanvasTexture` + noise → check **Solar System Scope / NASA Visible Earth / Poly Haven**
- Assembling realistic vehicles/buildings from `BoxGeometry`/`CylinderGeometry` → check **NASA 3D Resources / Poly Pizza / Kenney / Khronos glTF**
- Fabricating starfields, orbital parameters, or geography via `Math.random()` → check **HYG Star Database / NASA JPL / Natural Earth**
- Synthesizing realistic SFX via `OscillatorNode` → check **NASA Audio / Kenney Audio / Freesound (CC0)**
- Guessing unverified asset URLs → **zero fabricated URLs**; download binary assets via CLI to `public/assets/` and verify integrity to prevent WebGL CORS errors and 404 HTML payloads

---

## 💰 The Tokenomics Axiom: Read & Fetch Beats Scratch Generation

| Dimension | Open-Source First (Read Code / CLI Fetch Assets) | Scratch Generation (Autoregressive Output) |
| :--- | :--- | :--- |
| **Token Cost** | **Ultra-Low**: Text source uses cheap Input Tokens (1/3–1/20 of output); binary textures/models/datasets download via CLI with **0 context overhead** | **Prohibitively Expensive**: Output tokens dominate API bills |
| **Speed & Latency** | **Seconds**: Parallel prefill & direct CLI download; only lightweight glue code is generated | **Minutes**: Slow token-by-token decoding, prone to truncation |
| **Quality Ceiling** | **Production-Grade**: Battle-tested code, real satellite imagery, authentic scientific data | **Brittle & Artificial**: Hidden bugs, plastic visuals, fabricated data |

---

## ⚖️ Ethics, License Compliance & Dual-Track Attribution

- **License Priority**: `Public Domain (NASA / CC0)` > `MIT / Apache-2.0 / BSD / CC-BY 4.0`. Avoid `CC BY-NC`, `CC BY-ND`, or unlicensed assets in commercial/general projects unless explicitly approved by the user.
- **Dual-Track Attribution**: Every ported algorithm/shader, core library, and open texture/model/dataset/audio asset must be credited in both **in-code headers** and the project **`README.md` Acknowledgements & Credits** section.

---

## 🛡️ Full-Spectrum Three-Tier Defense Model

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Tier 3: System & Product Level                                             │
│ Scenarios: Solo-building IM/Chat, collaborative docs, custom Coding Agent  │
│ Action: [Reality Check Protocol] Quantify complexity, push OSS bases       │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 2A: Visuals, Shaders & Deep Algorithms                                │
│ Scenarios: Black hole simulation, atmospheric scattering, fluid, physics   │
│ Action: [Prior Art Harvesting] Fetch OSS source + glue code + attribution  │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 2B: Open Visual, 3D, Audio & Data Assets                              │
│ Scenarios: Planet textures, HDRIs, GLB models, HYG stars, GeoJSON, SFX     │
│ Action: [BOM + CLI Localize (Anti-CORS) + Verify + License + Fallback]     │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 1: Libraries & Engineering Components                                 │
│ Scenarios: Drag-and-drop, virtual lists, date-time, validation, JWT, retry │
│ Action: [Ecosystem Check] Inspect deps, avoid deprecated libs, write glue  │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚠️ Scope: Practical Delivery vs. Pure Benchmarking

* **Production Engineering Focused**: Designed for real-world velocity, artifact quality, maintainability, and token efficiency.
* **Benchmark Escape Hatch**: If the goal of the session is to test raw model limits (e.g., whether a raw model can hand-write a black hole shader unaided), disable this skill and run in raw model mode.

---

## 📂 Project Structure

```
open-source-first/
├── SKILL.md                          # Core Agent spec (BOM, gates, routing, 3-tier defense)
├── README.md                         # Chinese Documentation (Default Landing Page)
├── README.en.md                      # English Documentation
└── references/
    ├── common-ecosystems.md          # Tier 1: Deprecated traps vs Modern standards
    ├── creative-and-shaders.md       # Tier 2A: Low-token shader & visual porting guide
    ├── frontend-motion-and-showcase.md # Tier 2A: Frontend motion, 3D product showcases & live-site benchmarking
    ├── open-assets-and-data.md       # Tier 2B: Textures, HDRI, 3D models, datasets, SFX & anti-CORS guide
    ├── product-level-alternatives.md # Tier 3: Open-source giants (IM, Agents, Docs)
    └── search-playbook.md            # High-signal queries, raw fetch & CLI asset download verification
```

---

## 🚀 Installation & Usage

### 1. DeepSeek Harness (DSH) / `.agents` Standard
```powershell
~/.dsh/skills/open-source-first/
# or
~/.agents/skills/open-source-first/
# or project-level
<project-root>/.agents/skills/open-source-first/
```

### 2. Claude Code CLI
```powershell
# Global:
~/.claude/skills/open-source-first/

# Project-level:
<project-root>/.claude/skills/open-source-first/
```

### 3. Cursor / Windsurf
Paste the body of `SKILL.md` into `.cursorrules` / `.windsurfrules` or your rules directory.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
