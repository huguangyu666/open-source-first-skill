---
name: open-source-first
description: Enforces rigorous research before action across code, open assets, open datasets, and frontend motion/showcase benchmarking — covering production-grade libraries, shader/algorithm harvesting, open 2D/3D/audio/scientific assets (textures, GLB models, HDRIs, star catalogs, SFX), scroll choreography & live-site design benchmarking (learning architecture/pacing without scraping proprietary assets), dual-track open-source attribution, license checks, and sanity checks against reinventing existing products. Use this skill in practical engineering.
---

# Open-Source First: 实战导向，调研先行，全要素开源优先

## 适用范围与边界声明 (Scope & Context)

1. **实战工程交付专属**：
   本 Skill 的唯一目标是**提升实际生产交付效率、降低 Token 与时间成本、保证工程产物质量**。
2. **能力评测脱离通道 (Escape Hatch for Benchmarking)**：
   若用户当前对话的核心目的是**测试大模型的裸能力极限**（例如：评估模型在无外力协助下能否徒手手搓出黑洞 Shader、能否裸写 B 树或微型操作系统），**应当切换为不加载 Harness 插件或关闭本技能的裸模型测试模式**。在实战工程中，严禁为了“秀能力”而进行高成本的手搓。

---

## 🧭 参考手册按需加载路由 (Reference Routing)

遇到对应场景时，**必须先读取对应参考手册**，不要靠记忆猜测：

| 任务触发信号 | 必读参考手册 |
| :--- | :--- |
| 引入通用业务库、选型防踩坑（拖拽、日期、校验、虚拟列表、HTTP/重试等） | `references/common-ecosystems.md` |
| 涉及 3D 渲染、GLSL Shader、物理模拟、粒子/流体/黑洞等高难视觉算法 | `references/creative-and-shaders.md` |
| 涉及**前端动效、3D 产品展示、滚动叙事（Scrollytelling）、标杆网站参考** | `references/frontend-motion-and-showcase.md` |
| 涉及**贴图/星球纹理、HDRI、3D 模型、真实科学/地理数据集、音效、字体** | `references/open-assets-and-data.md` |
| 用户意图从零自研大型系统（IM、Coding Agent、协同文档等） | `references/product-level-alternatives.md` |
| 需要执行高信噪比联网检索、直连抓取 Raw 源码或 CLI 下载校验资产 | `references/search-playbook.md` |

---

## ⭐️ 实战第一铁律：调研与物料盘点先行 (Research & BOM Before Action)

> **未谋先动是万恶之源。任何非琐碎任务，严禁在未经调研前直接提笔写实现代码！**  
> 花费少量廉价 Input Token 做好前置调研，能避免后续因方向跑偏、API 幻觉、劣质手搓材质或重造轮子浪费 50,000+ 昂贵 Output Token。

在进入具体编码前，**必须执行双轨调研 + 物料清单（BOM）盘点，并在回复开头简明汇报调研结论**：

```
[任务输入]
    │
    ▼
┌──────────────────────────────────────────────────────────┐
│ 1. 内部工程调研 (Internal Research)                       │
│ 检查 package.json / go.mod / pyproject.toml 及现有目录    │
│ 搞清楚：当前项目已有技术栈？版本号？已有可用轮子/资产？    │
└──────────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────────┐
│ 2. 项目物料清单拆解 (Bill of Materials, BOM)              │
│ 复合/视觉/模拟项目必须按 5 个正交维度逐项盘点开源方案：    │
│ ① 架构/依赖库  ② 算法/Shader  ③ 贴图/HDRI/3D 模型        │
│ ④ 真实数据集   ⑤ 音频/音效/UI 字体图标                    │
└──────────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────────┐
│ 3. 外部生态调研 (External Research)                       │
│ 使用联网搜索与网页读取查证事实标准、先验实现与开放资产源  │
│ 搞清楚：最优开源解是谁？协议是否合规？直链是否可用？      │
└──────────────────────────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────────────────────────┐
│ 4. 调研结论同步 (Sync Findings with User)                │
│ 汇报现状盘点 + BOM 选型/移植与资产来源，再精准编码与落盘  │
└──────────────────────────────────────────────────────────┘
```

---

## 🚦 防手搓硬红线 (Anti-Patterns Gate)

凡是准备写出以下任何一类“硬搓”代码前，**必须先停手并尝试检索开源替代**（除非用户明确要求纯程序化生成/零外部依赖）：

1. **禁止手搓通用基础设施**：手写拖拽排序、虚拟滚动、跨时区日期计算、正则表单校验、JWT 编解码、退避重试循环。
2. **禁止凭空手搓复杂着色器与物理公式**：手写 Raymarching 引力透镜、Navier-Stokes 流体、大气散射、刚体物理碰撞引擎。
3. **禁止用低质程序化代码伪造写实资产**：
   - 用 `CanvasTexture` + 噪点画地球/火星/月球等写实星球表面 → 先找 **Solar System Scope / NASA Visible Earth / Poly Haven** 贴图；
   - 用 `BoxGeometry` / `CylinderGeometry` 拼写实飞船/载具/建筑 → 先找 **NASA 3D Resources / Poly Pizza / Kenney / Khronos glTF** `.glb` 模型；
   - 用 `Math.random()` 编造真实星空、行星轨道或地理坐标 → 先找 **HYG Star Database / NASA JPL / Natural Earth** 开源数据集；
   - 用 `OscillatorNode` 拼刺耳蜂鸣声冒充真实引擎/环境音效 → 先找 **NASA Audio / Kenney Audio / Freesound (CC0)** 采样。
4. **禁止无参考盲搓前端动效与 3D 展示**：
   - 做 Landing Page、3D 产品展示（如参考南孚国际官网 3D 电池展示、Apple 产品页）或滚动交互前，先调研**标杆网站的交互编排与技术路线**（实时 WebGL 还是序列帧 Canvas），并用 `GSAP ScrollTrigger` / `Lenis` / `Motion` / `@react-three/drei` / `Codrops` / `React Bits` 等成熟开源方案落地；
   - **版权红线**：参考商业闭源官网时**只学交互编排、运镜节奏与打光思路，严禁扒取对方闭源模型、贴图、图片、商用字体或混淆代码**。
5. **禁止杜撰资产 URL**：绝不凭记忆编造贴图/模型下载链接；每个 URL 必须经实际搜索或 HTTP 校验确认可用。

---

## 💰 底层经济学公理：读取与拉取远胜现场手搓

| 维度 | 借力开源（读取源码 / CLI 拉取资产） | 从零手搓（Output 自回归生成） |
| :--- | :--- | :--- |
| **Token 成本** | **极度便宜**：文本源码走廉价 Input（约为输出 1/3~1/20）；二进制贴图/模型/大数据集走 CLI 直接落盘，**0 Token 占用上下文** | **昂贵高昂**：输出 Token 是全网最贵计费项，反复调试动辄数万 Token |
| **速度与时延** | **秒级完成**：并行读取源码 / 秒级下载现成资产，只需输出少量胶水代码 | **逐字慢速解码**：耗时数分钟，极易中途截断 |
| **产物上限** | **工业级确定性**：社区验证过的真实代码、真实卫星贴图、真实天文数据 | **随机幻觉与塑料感**：隐蔽 Bug 多、视觉廉价、数据失真 |

> **🔥 注意区分文本与二进制**：
> - **纯文本源码（README / GLSL / 小型配置）**：用网页读取工具载入上下文，输出少量胶水代码适配；
> - **二进制与大型资产（2K/4K 贴图 / `.glb` 模型 / 音频 / 万行 CSV 星表）**：**严禁塞进 LLM 上下文**，必须通过终端命令（如 `curl -fSL` / Python）直接下载到项目静态目录（如 `public/assets/`），仅在需要时用 `head` 抽查少量表头。

---

## ⚖️ 工程底线、协议合规与双重致敬铁律 (Ethics, Licenses & Attribution)

> **享用开源成果却隐瞒来源、把别人的心血假装成自己凭空手搓，是恶劣的“代码洗稿（Code Laundering）”行为。**  
> 在代码与文档中堂堂正正致敬开源，同时遵守开源协议，是专业工程师的底线。

### 1. 协议合规优先级
- **首选**：`Public Domain (NASA / CC0)` > `MIT / Apache-2.0 / BSD / CC-BY 4.0`
- **避坑**：除非用户明确是纯非商用个人演示，否则应避开 `CC BY-NC`（禁止商用）、`CC BY-ND`（禁止修改）及版权不明的素材；若必须使用，务必提前向用户预警。

### 2. 双重强制致敬 (Dual-Track Attribution)
凡是**移植的开源算法/Shader、引用的核心开源库、引入的开源贴图/模型/数据集/音效**，必须执行双重致敬：

#### 轨道 1：代码文件头注释 (In-Code Header)
在移植的代码文件或资产加载模块顶部保留结构化致敬注释块：
```typescript
/**
 * ============================================================================
 * 来源致敬 (Open-Source Attribution)
 * 原作项目: [仓库名称 / Shadertoy 作品标题 / 资产来源名称]
 * 原作者:   [原作者 GitHub ID / 机构署名]
 * 原始链接: [GitHub 仓库 URL / Shadertoy 链接 / 资产主页]
 * 开源协议: [Public Domain / CC0 / MIT / Apache-2.0 / CC-BY 4.0 等]
 * 移植说明: [简要说明胶水适配、框架封装、本地化路径或改动]
 * ============================================================================
 */
```

#### 轨道 2：项目 README.md 鸣谢章节 (Project README Credits)
在项目的 `README.md` 文末显式包含/追加 `## 鸣谢与开源致敬 (Acknowledgements & Credits)` 章节：
```markdown
## 鸣谢与开源致敬 (Acknowledgements & Credits)

本项目在研发过程中站在了开源社区巨人的肩膀上，特别致敬以下优秀作品、资产与作者：
- **[代码/特效模块]**：核心实现移植自 [@作者名](原作者主页/链接) 的 [项目/作品名](原始链接)，采用 [开源协议] 授权。
- **[贴图/3D模型/数据/音效资产]**：采用 [机构/作者名](链接) 提供的 [资产名称](原始链接)，采用 [CC0 / Public Domain / CC-BY 4.0] 授权。
- **[核心依赖库]**：感谢 [项目名](链接) 提供的工业级底层支持。
```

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
│ 核心机制：【生态避坑与胶水集成】查现有依赖，避开废弃库，只写业务胶水         │
└────────────────────────────────────────────────────────────────────────────┘
```

### Tier 3: 战略级现实核验（冷水协议）
当用户提出从零自研大型成熟系统（IM、OS、协同富文本、Coding Agent）：
1. 量化从零手搓的 Token 代价与隐形工程深水区（时序一致、弱网自愈、离线推送、沙箱隔离等）；
2. 推荐行业开源天花板成品（必读 `references/product-level-alternatives.md`）；
3. 引导用户“借鸡生蛋”，基于成熟底座做二开或插件扩展。

### Tier 2A: 视觉特效与复杂算法（先验移植 4 步流）
1. **定向检索**：在 GitHub / Shadertoy 检索成熟开源先验（参考 `references/search-playbook.md`）；
2. **源码抓取**：直接读取原版核心 GLSL / 算法文件；
3. **轻量胶水输出**：映射 Uniforms（如 `iResolution` ➔ `u_resolution`, `iTime` ➔ `u_time`），包装为目标框架组件；
4. **双重致敬与性能调优**：补全双轨署名，按设备性能调整步数/采样率（详见 `references/creative-and-shaders.md`）。

### Tier 2B: 开源素材与真实数据（本地化 4 步流 + 兜底协议）
1. **按 BOM 检索开放源**：优先免登录、协议清晰的开放源（NASA / Poly Haven / Solar System Scope / Kenney / HYG / Wikimedia，详见 `references/open-assets-and-data.md`）；
2. **CLI 本地化落盘**：用终端下载至 `public/assets/`（避免 WebGL 外链 CORS 跨域与 403 防盗链，且不污染 LLM 上下文）；
3. **完整性与协议校验**：确认 HTTP 200 且文件非 HTML 报错页，记录协议并在 README 致敬；
4. **受阻降级兜底**：若遇登录墙、反爬拦截或网络受限无法自动下载，**先切免登录备选源**；若仍不可得，在代码中按标准本地路径写好加载器 + 显式占位降级，并把**准确的下载页面链接与目标存放路径**清楚交代给用户，绝不悄无声息退回劣质手搓。

### Tier 1: 依赖与工程组件（生态避坑与胶水集成）
1. **内部调研**：先查项目已有依赖，绝不重复引入同功能库；
2. **外部避坑**：拒绝废弃老库（如 `moment.js` → `date-fns`，`react-beautiful-dnd` → `@dnd-kit/core`，详见 `references/common-ecosystems.md`）；
3. **只写胶水层**：直读官方最新 README Quickstart，消除 API 幻觉，只写业务数据转换与事件绑定。
