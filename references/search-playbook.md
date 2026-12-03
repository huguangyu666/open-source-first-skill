# 高信噪比检索、源码直连与资产落盘战术手册 (Search & Fetch Playbook)

本手册指导 AI **如何善用宿主环境的联网搜索、网页读取与终端下载能力**，以极高的信噪比和极低的 Token 消耗完成技术选型、源码移植、开放资产拉取与方案论证，彻底消除“API 幻觉”与“URL 幻觉”。

---

## 一、定向搜索查询模式 (High-Signal Query Patterns)

**禁止使用宽泛无意义的自然语言**，按层级使用以下战术级组合查询：

### 1. 寻找 Tier 1 生态事实标准 (Libraries)
* `awesome-<生态/语言> <功能关键词> github`
  * *示例*：`awesome-react virtual scroll github` 或 `awesome-python retry library`
* `best <技术栈> <需求> library latest`
  * *示例*：`best react drag and drop library latest`
* `site:npmtrends.com <候选1> vs <候选2>`
  * *示例*：`site:npmtrends.com @dnd-kit/core vs react-beautiful-dnd`

### 2. 寻找 Tier 2A 视觉特效、Shader、物理算法与前端动效先验 (Shaders & Motion)
* `site:shadertoy.com "<特效关键词>"`
  * *示例*：`site:shadertoy.com "black hole" "lensing"`
  * *示例*：`site:shadertoy.com "atmospheric scattering" rayleigh`
* `github <关键词> (threejs OR webgl OR glsl) stars:>50`
  * *示例*：`github "black hole" threejs stars:>50`
* **前端动效与 3D 产品展示标杆**：
  * `site:tympanus.net/codrops <3d OR scroll OR webgl OR transition>`（MIT 开源创意动效源码）
  * `site:awwwards.com <product showcase OR 3d OR webgl>`（仅参考交互编排与技术路线，不扒闭源资产）
  * `github "gsap" "scrolltrigger" threejs OR "exploded view"`
  * `react-three-fiber drei ScrollControls Environment example`

### 3. 寻找 Tier 2B 开源贴图、3D 模型、真实数据集与音效 (Assets & Data)
* **星球/PBR 贴图与 HDRI**：
  * `site:solarsystemscope.com/textures`
  * `site:polyhaven.com <材质/HDRI关键词>`
  * `"NASA Visible Earth" <planet/earth> texture equirectangular`
* **3D 模型（`.glb` / `.gltf`）**：
  * `site:github.com/nasa/NASA-3D-Resources <航天器/行星关键词>`
  * `site:kenney.nl/assets <3d OR space OR audio>`
  * `"glTF" OR "glb" <模型关键词> CC0 github`
* **真实科学/地理数据集**：
  * `github "HYG-Database" star catalog csv`
  * `"NASA Planetary Fact Sheet" orbital parameters`
  * `github "natural-earth-vector" geojson`
* **开源音效与字体**：
  * `site:freesound.org <音效关键词> "Creative Commons 0"`
  * `"NASA Audio Collection" <关键词> public domain`

### 4. 寻找 Tier 3 顶级开源系统成品 (Product-Level Giants)
* `best open source alternatives to "<商业产品>"`
  * *示例*：`best open source alternatives to "Slack"` / `"Notion"`

### 5. 探查维护活跃度与破坏性更新 (Liveness & Migration)
* `"<库名>" github releases OR changelog`
* `"<库名>" migration guide v<旧版> to v<新版>`

---

## 二、纯文本资产：直连抓取权威端点 (Eliminate API Hallucinations)

不要整页爬取臃肿文档站。锁定仓库或包名后，直接用网页读取能力抓取以下纯文本端点：

1. **官方最新 README（确认真实导入路径与 API 签名）**：
   ```
   https://raw.githubusercontent.com/<owner>/<repo>/HEAD/README.md
   ```
   *(若 HEAD 不生效，尝试 `main` 或 `master`)*
2. **核心 Shader / 算法源码**：
   ```
   https://raw.githubusercontent.com/<owner>/<repo>/HEAD/shaders/fragment.glsl
   ```
3. **npm 包最新版本与类型信息**：
   ```
   https://registry.npmjs.org/<package-name>/latest
   ```
4. **Python PyPI 包最新版本与依赖**：
   ```
   https://pypi.org/pypi/<package-name>/json
   ```
5. **Poly Haven 开放资产 API（直接拿 CC0 贴图/HDRI 精确下载链接）**：
   ```
   https://api.polyhaven.com/files/<asset_id>
   ```

---

## 三、二进制与大型资产：CLI 本地化下载与校验 (Zero Context Bloat)

对于**贴图（JPG/PNG/WebP/HDR）、3D 模型（GLB/GLTF）、音频（MP3/OGG）、大型数据集（CSV/GeoJSON）**：
- **严禁用网页读取工具塞进 LLM 上下文**；
- 必须用终端命令直接下载到项目本地静态目录（如 `public/assets/`），避免 WebGL 外链 CORS 跨域报错；
- **必须校验下载结果**，防止把 404/防盗链 HTML 错误页误当成图片或模型。

### 下载与校验参考命令
```bash
# 1. 下载到项目静态目录（-f 遇到 HTTP 4xx/5xx 报错退出，-S 显示错误，-L 跟随重定向）
mkdir -p public/assets/textures
curl -fSL "<已验证的真实直链>" -o public/assets/textures/earth_2k.jpg

# 2. 校验文件非空且不是 HTML 报错页（跨平台可用 Python 检查）
python -c "
import os
p = 'public/assets/textures/earth_2k.jpg'
size = os.path.getsize(p)
head = open(p, 'rb').read(32)
print('bytes:', size, 'header:', head[:16])
assert size > 1024 and not head.lstrip().startswith((b'<!DOCTYPE', b'<html', b'<HTML')), 'Invalid asset file!'
"
```

*(若在 Windows PowerShell 中下载，也可直接使用 `curl.exe -fSL ...` 或 `Invoke-WebRequest -Uri ... -OutFile ...`。)*

---

## 四、闭环落地流线

```
[1. 拆解 BOM + 定向搜索：同时锁定代码库、Shader、贴图/模型/数据/音效]
                                │
                                ▼
[2. 分流获取：纯文本源码 → 读取进上下文 ｜ 二进制/大数据集 → CLI 下载落盘并校验]
                                │
                                ▼
[3. 胶水集成 + 协议合规审查 + 双重致敬署名（代码头 + README Credits）]
```
