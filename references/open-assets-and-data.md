# 开源视觉素材、3D 模型、音频与真实数据集指南 (Open Assets & Data)

> **核心原则**：决定一个模拟、游戏、可视化或多媒体应用“是否拟真”的，往往不是代码行数，而是**真实的高质量资产与数据**。  
> **不要手搓的范围不仅限于代码——同样包括贴图、HDRI、3D 模型、真实世界数据集、音效与字体！**

---

## 一、防手搓红线（Asset Anti-Patterns Gate）

只要你准备写以下任何一种代码，**必须立刻停手，先检索开源资产**：

| 准备手搓的危险信号 | 为什么必须叫停？ | 正确的开源替代路径 |
| :--- | :--- | :--- |
| 用 `CanvasTexture` + Perlin/Simplex 噪声画地球/火星/月球表面 | 无论怎么调噪点都像廉价塑料球，缺乏真实地形与云层细节 | 拉取 **Solar System Scope / NASA Visible Earth** 真实 2K/4K 漫反射+法线+云层贴图 |
| 用 `BoxGeometry` / `CylinderGeometry` 拼写实飞船、建筑、载具 | 耗时耗 Token，成品像低模火柴盒 | 拉取 **NASA 3D Resources / Poly Pizza / Kenney / Khronos glTF** 现成 `.glb` 模型 |
| 用 `Math.random()` 撒白点当真实星空或编造行星轨道参数 | 既不科学也不真实，星座和比例全错 | 拉取 **HYG Star Database** 真实星表与 **NASA JPL** 行星物理/轨道数据 |
| 用 Web Audio `OscillatorNode` 合成引擎声、爆炸声、环境音 | 刺耳且廉价，毫无沉浸感 | 拉取 **Freesound (CC0/CC-BY) / NASA Audio / Kenney Audio** 真实采样 |
| 用手写 SVG Path 拼复杂图标或手写世界地图多边形 | 极易变形、体积大、维护难 | 使用 **Lucide / Tabler** 图标库与 **Natural Earth / GeoJSON** 开源地理数据 |

---

## 二、高信噪比免登录/开放资产源速查

优先选择**允许直连下载、协议清晰、无需账号墙**的开放源：

### 1. 贴图、PBR 材质、HDRI 与天文星球贴图
| 资源源 | 典型内容 | 协议 | 特点与用法 |
| :--- | :--- | :--- | :--- |
| **Poly Haven** (`polyhaven.com`) | 4K/8K PBR 材质、HDRI 环境贴图、3D 资产 | **CC0 (公有领域)** | 提供开放 JSON API（`https://api.polyhaven.com/files/<asset_id>`），可直接拿到精确下载直链 |
| **ambientCG** (`ambientcg.com`) | 2000+ PBR 材质（金属、岩石、地表、布料等） | **CC0** | 无版权限制，适合商业与开源项目 |
| **Solar System Scope** (`solarsystemscope.com/textures`) | 太阳系行星 2K/8K 等距柱状贴图（地表、云层、夜灯、星空银河） | **CC-BY 4.0** | 天文/航天模拟首选，需署名致敬 |
| **NASA Visible Earth / Blue Marble** | 真实卫星拍摄的地球、火星、月球高程与反照率贴图 | **Public Domain** | 权威科研级数据源，美国联邦政府公有领域资产 |
| **Wikimedia Commons** | 各类天文、地理、历史高清图片与贴图 | **PD / CC0 / CC-BY** | 需在文件页确认具体 License 与原始图直链 |

### 2. 3D 模型（优先 `.glb` / `.gltf`）
| 资源源 | 典型内容 | 协议 | 特点与用法 |
| :--- | :--- | :--- | :--- |
| **NASA 3D Resources** (`github.com/nasa/NASA-3D-Resources`) | 航天器、空间站、探测器、火星车、小行星 3D 模型 | **Public Domain** | 直接托管在 GitHub，可用 Raw / LFS / Release 链接拉取 |
| **Khronos glTF Sample Assets** (`github.com/KhronosGroup/glTF-Sample-Assets`) | 工业标准 PBR 测试模型（金属、玻璃、材质球等） | **CC0 / CC-BY 4.0** | 结构规范，最适合验证渲染管线 |
| **Kenney Assets** (`kenney.nl/assets`) | 风格化 3D 模型、UI 套件、飞船/场景包 | **CC0** | 质量极高、体积轻量、开箱即用 |
| **Poly Pizza / Quaternius** | 轻量级 Low-Poly 3D 模型（载具、建筑、生物、自然） | **CC0 / CC-BY** | 适合 WebGL 60 FPS 实时渲染 |
| **Sketchfab**（仅作备选） | 海量写实/科幻高精度模型 | 混合（筛选 CC-BY/CC0） | **注意**：下载通常需要账号登录，无法由 Agent 自动直连抓取时，按下方“降级兜底协议”交给用户手动下载 |

### 3. 真实世界与科学数据集（Open Datasets）
| 资源源 | 典型内容 | 协议 | 典型场景 |
| :--- | :--- | :--- | :--- |
| **HYG Star Database** (`github.com/astronexus/HYG-Database`) | 10 万+ 真实恒星的 3D 坐标、星等、色温、光谱型 | **CC-BY-SA 4.0** | 拟真星空渲染、星际导航 |
| **NASA JPL Horizons / Planetary Fact Sheet** | 行星轨道六根数、质量、半径、自转倾角、大气参数 | **Public Domain** | 真实太阳系轨道力学模拟 |
| **Natural Earth** (`github.com/nvkelso/natural-earth-vector`) | 全球国界、海岸线、地形、城市 GeoJSON/Shapefile | **Public Domain** | 地球仪、地图可视化、航线模拟 |
| **OpenStreetMap / Overpass API** | 全球建筑、道路、POI 矢量数据 | **ODbL** | 城市数字孪生、交通仿真 |

### 4. 音频与音效（SFX & Ambient）
| 资源源 | 典型内容 | 协议 | 特点 |
| :--- | :--- | :--- | :--- |
| **NASA Audio Collection** | 火箭发射、无线电通话、太空电磁波转换音频 | **Public Domain** | 航天模拟器极佳氛围素材 |
| **Kenney Audio** (`kenney.nl/assets`) | 科幻 UI 提示音、引擎、点击、碰撞音效 | **CC0** | 轻量 `.ogg/.mp3`，免登录打包下载 |
| **Freesound** (`freesound.org`) | 全球最大开源采样库（按 `CC0` 筛选） | **CC0 / CC-BY** | 完整原始音频下载需登录，但预览/开放镜像可检索确认 |
| **OpenGameArt** (`opengameart.org`) | 游戏配乐与各类环境音效 | **CC0 / CC-BY** | 免登录直链丰富 |

---

## 三、经典案例：拟真宇宙航行模拟器资产物料清单（BOM）

当用户要求“做一个拟真的宇宙航行模拟器”时，Agent 在写代码前应先拆解并同步如下 BOM，而不是只搜一个 Three.js 仓库就开始手搓：

| 模块维度 | ❌ 常见手搓翻车 | ✅ 开源优先方案 | 资产类型与落盘方式 |
| :--- | :--- | :--- | :--- |
| **3D 引擎与后处理** | 原生 WebGL 手写矩阵 | `three` + `postprocessing` (Bloom) | Tier 1 代码依赖（npm） |
| **核心 Shader** | 凭空推导大气散射/黑洞公式 | 移植 GitHub / Shadertoy 开源 Rayleigh 大气散射 & 黑洞 Shader | Tier 2A 代码移植（读取源码 + 胶水封装） |
| **行星表面材质** | `CanvasTexture` 画噪点球 | Solar System Scope 2K 行星贴图（漫反射 + 法线 + 云层 + 夜灯） | Tier 2B 视觉资产（CLI 下载至 `public/textures/`） |
| **星空背景与恒星** | `Math.random()` 随机白点 | HYG Star Database（取亮星前 5000 颗 CSV/JSON）+ 银河系天空球贴图 | Tier 2B 数据+贴图（CLI 下载至 `public/data/`） |
| **飞船 3D 模型** | 圆柱+长方体拼积木 | NASA 3D Resources 开源 `.glb` 航天器模型 | Tier 2B 3D 模型（CLI 下载至 `public/models/`） |
| **行星轨道参数** | 随便填 `radius = 10, speed = 0.01` | NASA Planetary Fact Sheet 真实半长轴/偏心率/倾角（做对数比例压缩） | Tier 2B 真实数据（JSON 配置 + 注明来源） |
| **音效与 HUD** | 静音或蜂鸣器正弦波 | NASA Audio / Kenney Sci-Fi SFX + Google Fonts 等宽科幻字体 | Tier 2B 音频与字体（本地化或官方 CDN） |

---

## 四、资产本地化、防 CORS 与防幻觉铁律

二进制与多媒体资产的处理方式**完全不同于纯文本源码**：

1. **严禁把二进制/大数据集读进上下文**：
   - 几 MB 的贴图、`.glb` 模型、音频或上万行 CSV **绝对不要**用网页读取工具塞进 LLM Context，否则瞬间撑爆上下文。
   - 正确做法：通过检索确认真实直链后，使用终端命令（`curl -fSL` 或 Python 脚本）**直接下载到本地静态目录**（如 `public/assets/`），需要看数据结构时只用 `head -n 20` 抽查前几行。
2. **严禁 URL 幻觉（Zero Fabricated URLs）**：
   - 绝不凭记忆编造 `https://nasa.gov/.../earth_4k.jpg` 这类未验证链接。每一个写入代码或下载脚本的 URL 都必须来自实际搜索结果或已通过 `HTTP 200` 校验。
3. **强制本地化以避开 CORS 地狱**：
   - WebGL 的 `TextureLoader` / `GLTFLoader` 直接请求第三方外链极易触发 CORS 跨域拦截或 403 防盗链。
   - 生产与本地演示项目应优先将轻量开源资产（如 2K JPG/WebP 贴图、压缩后的 GLB）下载到项目 `public/assets/` 目录，由本地静态服务加载。
4. **下载后完整性校验**：
   - 下载完成后必须检查文件大小与文件头类型（防止服务器返回了 404/防盗链 HTML 页面却被保存成 `.jpg` 或 `.glb`）。
5. **开源协议分级审查**：
   - **优先顺序**：`Public Domain (NASA / CC0)` > `MIT / Apache-2.0 / BSD / CC-BY 4.0`。
   - **合规提醒**：除非用户明确是纯非商用个人演示，否则应**避开 `CC BY-NC`（禁止商用）、`CC BY-ND`（禁止修改）及版权不明的素材**；若必须使用，需在汇报调研结论时主动向用户预警。
   - 凡引入的外部资产，均需纳入 `README.md` 的 **鸣谢与开源致敬** 章节（写明资产名、作者/机构、原始链接与协议）。

---

## 五、获取受阻时的降级兜底协议 (Fallback Protocol)

当某个理想资产因为**需要登录、反爬拦截、体积过大（如 500MB 原始模型）或网络离线**无法由 Agent 自动下载时，**禁止一声不吭地退回劣质手搓**：

1. **先换免登录开放源**：例如 Sketchfab 需登录 → 切换至 NASA 3D Resources / Poly Pizza / Kenney / GitHub 开源仓库。
2. **若仍无法自动拉取，执行“预留挂载位 + 明确交接”**：
   - 在代码中按规范写好标准资产加载逻辑（指向如 `public/assets/models/ship.glb`）；
   - 提供一个**显式标注为占位符（Placeholder）**的轻量降级渲染，确保项目能先跑起来不报错；
   - 在回复中清晰列出**推荐资源的准确页面链接、推荐分辨率/格式、目标存放路径**，方便用户一键下载放入目录即可自动生效。
