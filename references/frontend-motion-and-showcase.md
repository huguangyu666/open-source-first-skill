# 前端动效、3D 产品展示与标杆网站参考指南 (Frontend Motion & Showcase Benchmarking)

> **核心原则**：高级的前端动效与 3D 产品展示（如南孚国际官网 3D 电池展示、Apple 产品页、Awwwards 获奖站点）绝不是“物体匀速自转 + 生硬淡入”。  
> 在写动效前，应先做**标杆网站交互解构（学编排、学路线、不盗闭源资产）**，再优先复用**成熟开源动效引擎与创意组件库**。

---

## 一、商业标杆参考 vs 开源动效复用：版权与道德红线

在调研参考优秀商业网站（例如南孚国际官网的 3D 电池拆解展示、Apple 产品页、Stripe、Linear、Awwwards / Three.js Showcase 站点）时，**必须严守以下边界**：

| 维度 | ✅ 鼓励参考与借鉴（合法且高 ROI） | ❌ 严禁行为（版权与道德红线） |
| :--- | :--- | :--- |
| **商业闭源官网** | **白盒解构交互与技术方案**：研究其滚动叙事节奏（`0%→30%→60%→100%` 镜头节点）、爆炸拆解动画编排、打光氛围（HDRI 环境反射 + 轮廓光 + 接触阴影）、技术路线（实时 WebGL 还是序列帧 Canvas）与文案动效呼应 | **严禁扒取商业闭源资产**：不得直接盗用目标官网的 `.glb/.gltf` 模型、贴图、产品照片、商业字体、Logo，也不得反混淆拷贝其闭源业务代码 |
| **开源创意与动效库** | **按协议直接移植或安装复用**（见下方清单），并严格执行**代码文件头 + README Credits 双重致敬** | 抹去原作者信息或违背开源协议条款 |

> **落地闭环**：商业官网提供“审美与交互编排标杆”，开源动效库（GSAP / Lenis / drei / Codrops）提供“底层实现”，开源资产（见 `references/open-assets-and-data.md`）或用户自有模型提供“合法视觉素材”。

---

## 二、3D 产品展示的三条主流技术路线（先选路，再编码）

面对“做一个像南孚国际/Apple 官网那样的 3D 产品滚动展示页”，**不要无脑直接上手写原生 Three.js**，先按场景选对路线：

| 技术路线 | 核心开源栈 | 适用场景与优势 | 典型短板 |
| :--- | :--- | :--- | :--- |
| **1. 实时 WebGL 3D 渲染** | `Three.js` / `React Three Fiber` + `@react-three/drei` (`ScrollControls`, `Stage`, `Environment`, `ContactShadows`) + `GSAP ScrollTrigger` + `Lenis` | 需要**用户自由拖拽旋转、实时金属/玻璃高光反射、部件实时爆炸拆解（Exploded View）、动态换色/热点标注** | 依赖高质量 `.glb` 模型与合理打光；低端移动端需控面数与 DPR |
| **2. 滚动驱动高清序列帧**（经典 Apple AirPods 方案） | `<canvas>` + 预加载 WebP 序列帧 + `GSAP ScrollTrigger` + `Lenis` | 离线渲染级画质（复杂流体、微距材质、影视级折射）、**移动端 60 FPS 最稳、几乎不吃 GPU 实时着色** | 无法自由 360° 任意角度拖拽，需提前导出序列帧素材 |
| **3. 轻量交互 3D / 矢量引擎** | `Spline` / `Rive` / `Lottie` | 营销页轻量 3D 装饰、状态机驱动的精致 UI 微交互，设计师可直接导出接入 | 深度自定义 Shader 或复杂业务联动能力弱于纯代码 WebGL |

---

## 三、高信噪比开源动效引擎与创意源码库

拒绝手写复杂的 `requestAnimationFrame` 滚动进度计算、阻尼物理弹簧或粗糙 CSS 关键帧，优先使用以下事实标准：

### 1. 动效编排与滚动引擎（Tier 1 级基础设施）
| 库 / 工具 | 定位 | 为什么优先用它？ |
| :--- | :--- | :--- |
| **GSAP + `ScrollTrigger`** | 工业级时间轴与滚动驱动动画引擎 | 商业级 Landing Page 与 3D Scrollytelling 事实标准，精确控制 `scrub`、`pin`、多段关键帧 |
| **Lenis** (`lenis`) | 现代轻量惯性平滑滚动 | 解决原生滚轮生硬卡顿，与 GSAP / Three.js 配合如丝般顺滑 |
| **Motion** (`motion` / 原 Framer Motion) | React 声明式物理弹簧与布局动效 | `layoutId` 共享元素过渡、手势拖拽、入场编排开箱即用 |
| **`@react-three/drei`** | React Three Fiber 瑞士军刀组件库 | 内置 `Environment` (HDRI 打光)、`ContactShadows`、`Float`、`Html` 3D 标注、`ScrollControls`，省去上千行样板代码 |

### 2. 可合法移植的开源创意动效与 UI 源码库（Tier 2A 级先验）
| 开源站点 / 仓库 | 内容特色 | 协议与用法 |
| :--- | :--- | :--- |
| **Codrops (Tympanus)** (`tympanus.net/codrops` & `github.com/codrops`) | 全球顶级创意前端动效、WebGL 过渡、滚动排版实验 | 绝大多数 Demo 附完整 GitHub **MIT** 源码，可直接学习/移植并署名致敬 |
| **React Bits** (`reactbits.dev`) | 高质感 React 文字动效、背景着色器、卡片/微交互组件 | 开源可复制集成，极适合现代科技感 Landing Page |
| **Magic UI** / **Aceternity UI** / **Motion Primitives** | Tailwind + Motion 打造的炫酷 Hero、Bento Grid、光束、3D 悬浮卡片 | 开源组件范例，免去从零手搓高级 UI 质感 |
| **Three.js / R3F 官方 Examples** (`threejs.org/examples` & `docs.pmnd.rs`) | 材质、光照、后处理、相机控制、GLTF 动画官方标杆 | 官方维护、API 始终与最新版本对齐 |

---

## 四、经典案例拆解：高质感 3D 产品展示（如 3D 电池/硬件拆解页）落地清单

如果用户希望做出类似“南孚国际官网 3D 电池展示”的沉浸式网页，动笔前应按以下 5 项清单对齐方案：

1. **滚动叙事分镜表（Scroll Choreography）**：
   - `0% - 25%`（Hero 首屏）：产品居中微浮（`Float`），柔和轮廓光勾勒金属外壳，随滚轮缓慢旋转展示品牌/主视觉。
   - `25% - 60%`（结构拆解 / Exploded View）：`ScrollTrigger` 驱动外壳、电芯、密封圈等子 Mesh 沿轴线平滑分离，同步高亮左侧/右侧技术卖点文案。
   - `60% - 85%`（特写与微交互）：相机平滑推进至核心结构，支持鼠标悬停热点标注（3D Pin）或切换材质/视角。
   - `85% - 100%`（收束复原）：部件回弹合拢，过渡至规格参数与 CTA 按钮。
2. **电影级打光标配（杜绝塑料感）**：
   - 必须挂一个**真实摄影棚 HDRI 环境贴图**（从 Poly Haven CC0 拉取，或使用 `drei` `<Environment preset="studio" />`）提供金属与塑料的高级高光反射；
   - 配合 1 盏主光 + 1 盏冷/暖色边缘轮廓光（Rim Light）+ 柔和底部接触阴影（`ContactShadows`）。
3. **合法 3D 模型来源**：
   - 优先使用用户自有 `.glb` 工业模型，或检索 CC0/CC-BY 开源硬件/电池 `.glb` 模型（并启用 Draco 压缩控体积）；若需“爆炸拆解”，确认模型内部包含独立命名子网格（Sub-meshes）。
4. **性能与降级保障**：
   - 限制 `dpr={[1, 2]}`、开启按需/视口内渲染（离屏暂停 `requestAnimationFrame`）、移动端自动降低阴影与抗锯齿开销，并尊重系统 `prefers-reduced-motion`。
5. **双重致敬**：
   - 若移植了 Codrops / React Bits / Poly Haven HDRI / 开源 `.glb`，同步记录在代码头注释与 `README.md` 鸣谢章节。
