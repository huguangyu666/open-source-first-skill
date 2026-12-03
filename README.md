<div align="right">
  <strong>简体中文</strong> | <a href="README.en.md">English</a>
</div>

<div align="center">

# Open-Source First (禁止造轮子 Skills)

**面向 AI Coding Agent 的全要素实战防造轮子守则**  
*调研与 BOM 先行 · 代码/素材/数据全覆盖 · 开源道德与协议合规 · 三阶防御模型*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/huguangyu666)
[![Support](https://img.shields.io/badge/Agent-Claude%20Code%20%7C%20DSH%20%7C%20Cursor-orange)](README.md)

</div>

---

## 📌 核心宗旨

在真实软件交付中，**AI 最致命的毛病是“急于敲代码”和“从零手搓一切”**。  
这不仅发生在代码层面（手写拖拽、虚拟滚动、凭空手搓黑洞 Shader、单人手搓 IM 挑战 Slack），更频繁发生在**非代码资产与数据层面**——例如做一个“拟真的宇宙航行模拟器”时，用 `Canvas` 噪点画塑料地球、用长方体拼火柴盒飞船、用 `Math.random()` 撒假白点当星空、用蜂鸣器正弦波冒充引擎音效，却完全不去拉取开源社区现成的真实星球贴图、NASA 3D 模型、HYG 真实星表与 CC0 音效。

**本项目为 Coding Agent（Claude Code / DeepSeek Harness / Cursor / Antigravity 等）打造了一套【代码 + 资产 + 数据】全要素开源优先与调研先行规约，将 AI 从“劣质轮子工”蜕变为清醒的“架构师与高质量开源资源整合专家”。**

---

## ⭐️ 实战第一铁律：调研与物料清单 (BOM) 先行

> **未谋先动是万恶之源。任何非微小任务，严禁在未经调研前直接提笔写实现代码！**

在进入具体编码前，Agent **必须执行双轨调研 + 物料清单（BOM）拆解，并在回复开头简明汇报调研结论**：

```
                    [接收开发需求]
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│ 1. 内部工程调研 (Internal Research)                       │
│ 检查 package.json / pyproject.toml / go.mod 及目录        │
│ 摸清底细：当前项目已有技术栈？版本号？已有可用轮子/资产？  │
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│ 2. 项目物料清单拆解 (Bill of Materials, BOM)              │
│ 复合/视觉/模拟项目按 5 个正交维度逐项盘点开源方案：        │
│ ① 架构/依赖库  ② 算法/Shader  ③ 贴图/HDRI/3D 模型        │
│ ④ 真实数据集   ⑤ 音频/音效/UI 字体图标                    │
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│ 3. 外部生态调研 (External Research)                       │
│ 联网检索与查证社区事实标准、先验实现与免登录开放资产源    │
│ 摸清行情：最优开源解是谁？协议是否合规？直链是否可用？    │
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│ 4. 调研结论先行对齐 (Sync Findings First)                 │
│ 先汇报现状 + BOM 选型/移植与资产来源，再精准编码与落盘    │
└──────────────────────────────────────────────────────────┘
```

### 典型对照：以“拟真宇宙航行模拟器”为例
* ❌ **错误做法（全链路手搓）**：用 `CanvasTexture` 噪点画地球、用圆柱长方体拼飞船、用随机数撒白点当星空、凭空推导引力透镜 Shader。耗费数万昂贵 Output Token，成品依然塑料感十足。
* ✅ **正确做法（代码 + 资产 + 数据全要素开源优先）**：先列 BOM 盘点——`Three.js` + `postprocessing`（Tier 1 依赖）、移植开源大气散射与黑洞 Shader（Tier 2A 代码先验）、通过 CLI 本地化拉取 Solar System Scope 行星 2K 贴图、NASA 3D Resources 飞船 `.glb`、HYG 真实星表与 NASA/Kenney CC0 音效（Tier 2B 开放资产），补全双轨致敬，一次成型！

---

## 🚦 防手搓硬红线 (Anti-Patterns Gate)

只要 Agent 准备写出以下任一代码，必须立刻停手检索开源方案：
- 用 `CanvasTexture` + 噪点绘制写实星球/地表材质 → 检索 **Solar System Scope / NASA Visible Earth / Poly Haven**
- 用 `BoxGeometry` / `CylinderGeometry` 拼写实飞船/载具/建筑 → 检索 **NASA 3D Resources / Poly Pizza / Kenney / Khronos glTF**
- 用 `Math.random()` 编造星空、行星轨道或地理数据 → 检索 **HYG Star Database / NASA JPL / Natural Earth**
- 用 `OscillatorNode` 合成真实引擎/环境音效 → 检索 **NASA Audio / Kenney Audio / Freesound (CC0)**
- 凭记忆杜撰贴图或模型外链 → **严禁 URL 幻觉**，且二进制资产必须 CLI 本地化落盘并校验，避免 WebGL CORS 跨域与 404 报错

---

## 💰 底层经济学公理：读取与拉取远胜现场手搓

| 关键维度 | 借力开源（读取源码 / CLI 拉取资产） | 从零手搓（Output 自回归生成） |
| :--- | :--- | :--- |
| **Token 成本** | **极度便宜**：文本源码走廉价 Input（约为输出 1/3~1/20）；二进制贴图/模型/大数据集走 CLI 直接落盘，**0 Token 占用上下文** | **昂贵高昂**：输出 Token 是调用成本最大头 |
| **速度与时延** | **秒级完成**：并行读取源码 / 秒级下载现成资产，只需输出少量胶水代码 | **逐字慢速解码**：耗时数分钟，极易中途截断 |
| **产物上限** | **工业级确定性**：社区验证过的生产代码、真实卫星贴图与科学数据 | **随机浮动且塑料感强**：隐蔽 Bug 多、视觉失真 |

---

## ⚖️ 工程底线、协议合规与双重致敬铁律 (Dual-Track Attribution)

- **协议分级优先级**：`Public Domain (NASA / CC0)` > `MIT / Apache-2.0 / BSD / CC-BY 4.0`；商业/通用项目主动避开 `CC BY-NC`、`CC BY-ND` 与版权不明素材。
- **双重强制致敬**：凡移植的算法/Shader、引用的核心库与引入的贴图/模型/数据/音效资产，必须在**代码文件头注释**与**项目 `README.md` 鸣谢章节**同步署名致敬。

---

## 🛡️ 全要素三阶防御模型

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Tier 3: 系统与产品级 (Product / System Level)                               │
│ 典型场景：从零手搓 IM、自研协作文档、从零造 Coding Agent                     │
│ 核心机制：【冷水协议】量化 Token 与工程鸿沟，引导基于成熟开源基座二次开发     │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 2A: 视觉特效与复杂算法 (Shaders & Deep Algorithms)                     │
│ 典型场景：黑洞模拟、大气散射、GLSL 流体、物理模拟、后处理管线                │
│ 核心机制：【先验移植】读取开源源码 + 轻量胶水封装 + 双重致敬                 │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 2B: 开源素材与真实数据 (Open Assets & Datasets)                        │
│ 典型场景：行星贴图、HDRI、飞船 GLB 模型、HYG 星表、地理 GeoJSON、音效字体    │
│ 核心机制：【BOM 盘点 + CLI 本地化防 CORS + 校验 + 协议审查 + 降级兜底】       │
├────────────────────────────────────────────────────────────────────────────┤
│ Tier 1: 依赖与工程组件级 (Libraries & Components)                           │
│ 典型场景：拖拽排序、虚拟列表、日期计算、表单验证 (zod)、JWT 加密、重试       │
│ 核心机制：【生态避坑与胶水集成】查现有依赖，避开过时库，只写业务胶水         │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚠️ 适用边界说明：实战交付 vs 纯跑分测试

* **本 Skill 是【实战工程交付专属】**：衡量指标是交付效率、产物质量、维护成本与 Token 开销。
* **大模型能力基准测试（Benchmark）脱离通道**：若对话目的是测试纯裸模型徒手写 Shader/算法的能力极限，请关闭本技能或切换至裸模型环境。

---

## 📂 文件目录结构

```
open-source-first/
├── SKILL.md                          # AI 技能核心定义（含 BOM、红线、路由表与三阶防御）
├── README.md                         # 中文说明文档（默认首页）
├── README.en.md                      # 英文说明文档（English Documentation）
└── references/
    ├── common-ecosystems.md          # Tier 1: 废弃老库避坑表与现代事实标准对照
    ├── creative-and-shaders.md       # Tier 2A: 黑洞/特效/Shader 低 Token 移植指南
    ├── frontend-motion-and-showcase.md # Tier 2A: 前端动效、3D 产品展示与标杆网站参考（学编排不盗资产）
    ├── open-assets-and-data.md       # Tier 2B: 贴图/HDRI/3D模型/真实数据集/音效获取与防 CORS 落盘规范
    ├── product-level-alternatives.md # Tier 3: IM/Agent/协作文档开源天花板清单
    └── search-playbook.md            # 定向搜索、源码 Raw 直连与 CLI 资产下载校验手册
```

---

## 🚀 各平台安装与使用

### 1. DeepSeek Harness (DSH) / 通用 `.agents` 规范
将本项目放入全局或项目技能目录：
```powershell
~/.dsh/skills/open-source-first/
# 或
~/.agents/skills/open-source-first/
# 或项目内
<项目根目录>/.agents/skills/open-source-first/
```

### 2. Claude Code CLI
```powershell
# 用户全局生效：
~/.claude/skills/open-source-first/

# 仅当前项目生效：
<项目根目录>/.claude/skills/open-source-first/
```

### 3. Cursor / Windsurf
将 `SKILL.md` 的正文内容放入 `.cursorrules` / `.windsurfrules` 或对应的规则目录中即可。

---

## 📄 开源许可证

本项目遵循 [MIT License](LICENSE) 开源。
