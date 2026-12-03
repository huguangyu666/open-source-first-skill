# 视觉特效、Shader 与高难度算法移植指南 (Creative & Shader Harvesting)

在图形学、3D 渲染与物理模拟领域，**“从零手搓”的代价极其高昂**：
1. **Token 消耗海量**：手搓光线步进（Raymarching）、SDF 或微积分偏折公式，需要消耗数万 Token 反复试错调试，极易造成上下文膨胀。
2. **复刻精度不足**：吸积盘相对论光行差、大气 Rayleigh 散射、真实流体 Navier-Stokes 方程等深度细节，大模型单次生成极易出现视觉假感、边缘撕裂或帧率崩塌。

> **重要提醒**：只有 Shader 代码往往还不够拟真！如果场景同时涉及**行星贴图、星空 HDRI、飞船 3D 模型、真实星表数据或环境音效**，请务必配套查阅 `references/open-assets-and-data.md`，将“代码先验”与“真实资产”一并引入。

---

## 经典案例：网页端“黑洞（Black Hole）”模拟移植

### 1. 为什么手搓性价比极低？
* **真实黑洞的核心要素**：
  1. **事件视界 (Event Horizon)**：不可逃逸的绝对黑区。
  2. **引力透镜 (Gravitational Lensing)**：广义相对论时空弯曲产生的爱因斯坦环。
  3. **吸积盘相对论聚束 (Relativistic Beaming)**：旋转流体因多普勒频移导致一侧明亮一侧暗淡。
* 手搓需要消耗海量推理 Token 调参；而开源社区（如 Shadertoy / GitHub 上的 Schwarzschild/Kerr 黑洞着色器）早已有经过验证的成熟公式。

### 2. 极简移植流程 (Shadertoy / GitHub ➔ Three.js / React)

#### Step 1: 定向检索开源先验
使用联网搜索定向查询：
* `site:shadertoy.com "black hole" "lensing"`
* `github "black hole" (threejs OR webgl) stars:>50`

#### Step 2: 提取核心片元着色器 (Fragment Shader)
成熟开源项目的核心逻辑通常是独立的纯 GLSL 代码（可直接抓取 Raw 文件）：
```glsl
// 核心数学：光线步进与引力偏折微元示例
vec3 traceBlackHole(vec3 rayOrigin, vec3 rayDir, vec3 bhPos, float bhMass) {
    vec3 p = rayOrigin;
    vec3 dir = rayDir;
    float stepSize = 0.05;
    for (int i = 0; i < 128; i++) {
        vec3 toBH = bhPos - p;
        float dist = length(toBH);
        if (dist < 0.2) return vec3(0.0); // 视界
        vec3 accel = bhMass * normalize(toBH) / (dist * dist);
        dir = normalize(dir + accel * stepSize);
        p += dir * stepSize;
    }
    return sampleBackgroundStars(dir);
}
```

#### Step 3: 低成本胶水适配
将 Shadertoy 原生变量映射到 Three.js / WebGL：
* `iResolution.xy` ➔ `uniform vec2 u_resolution`
* `iTime` ➔ `uniform float u_time`
* `iMouse` ➔ `uniform vec2 u_mouse`
* `mainImage(out vec4 fragColor, in vec2 fragCoord)` ➔ `void main()` 配合 `gl_FragColor`

直接挂载到全屏 Quad 或 `THREE.ShaderMaterial`，几百 Token 即可在项目中还原高质量视觉效果。背景星空尽量搭配真实星空 HDRI / 银河贴图（见 `references/open-assets-and-data.md`），避免粗糙噪点。

#### Step 4: 协议核查与双重开源致敬声明 (Mandatory Attribution)
1. **先核查协议**：商业项目优先选用 `MIT` / `Apache-2.0` / `BSD` / `CC0` / `CC-BY 4.0` 授权的作品，**避开 `CC BY-NC`（非商用）或未声明协议的源码**（若仅作个人学习演示使用，须明确告知用户）。
2. **在生成的着色器或封装组件文件头部保留致敬注释块，并同步写入项目 `README.md` 的 Credits 章节：**

```typescript
/**
 * ============================================================================
 * 来源致敬 (Open-Source Attribution)
 * 原作项目: [开源黑洞项目名，如 ThreeJS-BlackHole]
 * 原作者:   [@原作者 GitHub ID / 署名]
 * 原始链接: [实际验证过的 GitHub / Shadertoy URL]
 * 开源协议: MIT
 * 移植说明: 将原生 GLSL Uniforms 映射至 Three.js ShaderMaterial，
 *          并针对移动端降低了 Raymarching 最大步数以保障 60 FPS。
 * ============================================================================
 */
```

---

## 其他高 ROI 移植领域

* **行星大气散射**：优先复用成熟开源 Rayleigh / Mie 大气散射 Shader（配合真实行星贴图）。
* **海洋与水面**：直用 Three.js 官方 `Water.js` 或开源 GLSL FFT Ocean，杜绝手写简陋正弦波浪。
* **物理碰撞与刚体**：直接集成 `rapier.js`（WASM 高性能）或 `cannon-es`，杜绝手写刚体碰撞方程。
* **后处理滤镜（Bloom / ToneMapping / GodRays）**：优先使用 `postprocessing` 库标准 Pass。
