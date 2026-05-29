# Shader 噪点功能入门指南（前端方向）

## 基础说明

Shader（着色器）是运行在 GPU 上的小程序，用于控制图形的渲染效果。对于前端开发者来说，最常用的是 **片元着色器（Fragment Shader）**，它决定了每个像素的最终颜色。

**噪点（Noise）** 是 Shader 中最基础也最重要的技术之一，用于生成"随机但连续"的视觉效果。它是一切程序化纹理（云朵、火焰、水面、地形等）的基石。

核心思想：在 GPU 上用数学函数生成伪随机、空间连续的信号，再通过 **FBM（分形布朗运动）** 和 **域扭曲** 产生多尺度细节。

### 两种常见的噪点类型

| 类型 | 原理 | 特点 |
|------|------|------|
| **Value Noise（值噪声）** | 在网格顶点赋予随机标量值，平滑插值 | 实现简单，速度较快，但略显"块状" |
| **Gradient Noise（梯度噪声/Perlin噪声）** | 在网格顶点赋予随机梯度向量，点积后插值 | 更自然，无明显网格人工痕迹，质量更高 |

---

## 一、前置知识：GLSL 基础

在编写噪点 Shader 前，需要了解最基本的 GLSL 概念。

### 片元着色器结构

```glsl
#ifdef GL_ES
precision mediump float;  // 精度限定：移动端和浏览器必须
#endif

uniform vec2 u_resolution;  // 画布尺寸（像素）
uniform float u_time;       // 时间（秒）
uniform vec2 u_mouse;       // 鼠标位置

void main() {
    // gl_FragCoord: 当前像素的屏幕坐标
    // 归一化到 0~1 范围（UV 坐标）
    vec2 uv = gl_FragCoord.xy / u_resolution;
    gl_FragColor = vec4(uv.x, uv.y, 0.0, 1.0);  // RGBA
}
```

### 关键知识点

- **`gl_FragCoord`**：当前像素的屏幕坐标，范围 `[0, resolution]`
- **UV 坐标**：归一化到 `[0, 1]` 的像素位置，是 Shader 编程的起点
- **`uniform`**：从 CPU（JavaScript）传入 GPU 的全局变量，所有像素共享
- **向量运算**：`vec2`、`vec3`、`vec4` 是 GLSL 的核心数据类型，支持分量访问（`.xyzw`、`.rgba`、`.stpq`）

### 前端运行环境

最轻量的方式是使用 [ShaderToy](https://www.shadertoy.com/) 在线编辑，或在 Three.js 中使用 `ShaderMaterial`：

```javascript
// Three.js 中的 Shader 使用示例
const material = new THREE.ShaderMaterial({
    uniforms: {
        u_time: { value: 0 },
        u_resolution: { value: new THREE.Vector2(window.innerWidth, window.innerHeight) }
    },
    vertexShader: `...`,
    fragmentShader: `...`  // 本文所有 GLSL 代码放这里
});
```

---

## 二、随机噪声（Random Noise）—— 最基础的起点

所有程序化噪点都从一个核心工具开始：**哈希函数（Hash Function）**。它能将输入坐标映射为一个"看似随机"的值——同一个输入永远得到相同的输出。

### 最经典的哈希函数

```glsl
float random(vec2 st) {
    return fract(sin(dot(st.xy, vec2(12.9898, 78.233))) * 43758.5453123);
}
```

**原理**：将坐标点乘两个魔数 → 取正弦波 → 乘以大数 → 取小数部分。魔数经过精心挑选，让输出分布均匀。

### 模拟电视雪花噪点

```glsl
void main() {
    vec2 uv = gl_FragCoord.xy / u_resolution;
    // 直接对 UV 坐标应用随机函数
    float n = random(uv);
    gl_FragColor = vec4(vec3(n), 1.0);
}
```

效果：每个像素完全独立，类似电视无信号时的雪花屏（白噪声）。

---

## 三、Value Noise（值噪声）—— 连续平滑的噪点

随机噪声的问题在于相邻像素互不相干，看起来不像真实世界的纹理。**Value Noise** 通过在网格顶点上采样随机值，再在顶点之间平滑插值，实现了"随机但连续"的效果。

### 核心原理

```
网格划分 → 每个网格顶点赋随机值 → 像素在网格内做平滑插值

  (i, j+1) --- (i+1, j+1)
     |    pixel     |
  (i, j)   ---  (i+1, j)
```

- `floor(st)`：提取整数部分，定位到网格顶点
- `fract(st)`：提取小数部分，得到像素在格子内的位置（0~1）
- 在 4 个顶点的随机值之间做平滑插值

### 完整实现

```glsl
// 哈希函数：输入坐标 → 伪随机值
float random(vec2 st) {
    return fract(sin(dot(st.xy, vec2(12.9898, 78.233))) * 43758.5453123);
}

// Value Noise：2D 值噪声
float noise(vec2 st) {
    vec2 i = floor(st);   // 网格顶点坐标（整数部分）
    vec2 f = fract(st);   // 格内偏移（小数部分）

    // 4 个顶点的随机值
    float a = random(i);
    float b = random(i + vec2(1.0, 0.0));
    float c = random(i + vec2(0.0, 1.0));
    float d = random(i + vec2(1.0, 1.0));

    // 平滑插值曲线：f*f*(3-2f)，即 smoothstep 的多项式形式
    // 保证导数在边界处为 0，避免出现可见的网格接缝
    vec2 u = f * f * (3.0 - 2.0 * f);

    // 双线性插值
    return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}

void main() {
    vec2 uv = gl_FragCoord.xy / u_resolution;
    // 乘以 5 来放大噪声的频率，看到更多细节
    vec2 pos = uv * 5.0;
    float n = noise(pos);
    gl_FragColor = vec4(vec3(n), 1.0);
}
```

### 为什么用 `f*f*(3-2f)` 而不是线性插值？

如果用 `f` 直接做线性插值，网格边界处的导数不连续，会出现可见的"接缝"（类似织物纹理）。Hermite 曲线在 0 和 1 处导数均为 0，过渡平滑无痕迹。

---

## 四、Gradient Noise（梯度噪声/Perlin噪声）—— 更自然的噪点

Value Noise 的"块状感"来自它在网格顶点只用了标量值。**Perlin Noise**（梯度噪声）在顶点赋予随机**方向向量**（梯度），然后计算从顶点到采样点的方向与梯度的点积，插值后得到更自然的曲面。

### 完整实现

```glsl
// 返回随机梯度向量（范围 -1~1）
vec2 random2(vec2 st) {
    st = vec2(
        dot(st, vec2(127.1, 311.7)),
        dot(st, vec2(269.5, 183.3))
    );
    return -1.0 + 2.0 * fract(sin(st) * 43758.5453123);
}

// Perlin Noise（梯度噪声）
float perlinNoise(vec2 st) {
    vec2 i = floor(st);
    vec2 f = fract(st);

    // 4 个顶点的梯度向量
    vec2 a = random2(i);
    vec2 b = random2(i + vec2(1.0, 0.0));
    vec2 c = random2(i + vec2(0.0, 1.0));
    vec2 d = random2(i + vec2(1.0, 1.0));

    // 从顶点指向采样点的方向向量
    vec2 fa = f;
    vec2 fb = f - vec2(1.0, 0.0);
    vec2 fc = f - vec2(0.0, 1.0);
    vec2 fd = f - vec2(1.0, 1.0);

    // 平滑曲线
    vec2 u = f * f * (3.0 - 2.0 * f);

    // 点积后插值
    float va = dot(a, fa);
    float vb = dot(b, fb);
    float vc = dot(c, fc);
    float vd = dot(d, fd);

    return mix(mix(va, vb, u.x), mix(vc, vd, u.x), u.y);
}
```

**对比 Value Noise 与 Perlin Noise**：
- Value Noise：块状感更强，像"模糊的像素画"
- Perlin Noise：更自然，像"烟雾"或"云朵"

---

## 五、FBM（分形布朗运动）—— 叠加多层细节

真实的自然纹理有多个尺度的细节。**FBM** 通过叠加不同频率和振幅的噪点层来模拟这种效果。

### 原理

```
FBM(p) = a1 * noise(f1 * p) + a2 * noise(f2 * p) + a3 * noise(f3 * p) + ...
```

频率（frequency）逐层加倍，振幅（amplitude）逐层减半，这就是**倍频程（Octave）**。

### 标准 FBM 实现

```glsl
#define OCTAVES 5

float fbm(vec2 p) {
    float value = 0.0;
    float amplitude = 0.5;
    float frequency = 1.0;

    for (int i = 0; i < OCTAVES; i++) {
        value += amplitude * noise(p * frequency);
        frequency *= 2.0;    // 频率翻倍
        amplitude *= 0.5;    // 振幅减半
    }
    return value;
}
```

### FBM 的变体

| 变体 | 公式 | 效果 |
|------|------|------|
| **标准 FBM** | `sum a*noise(p)` | 柔和云朵效果 |
| **Ridged（山脊）** | `sum a*abs(noise(p))` | 尖锐山脊/闪电 |
| **Sinusoidal Ridged** | `sum a*sin(noise(p)*k)` | 周期性山脊/熔岩 |
| **域扭曲（Domain Warp）** | `fbm(p + fbm(p))` | 湍流/水波/烟雾 |

---

## 六、实战：制作完整的噪点纹理 Shader

下面是一个可以直接在 ShaderToy 或 Three.js 中运行的完整示例，结合了 Value Noise 和 FBM。

### 完整 GLSL 代码

```glsl
#ifdef GL_ES
precision mediump float;
#endif

uniform vec2 u_resolution;
uniform float u_time;

// ---- 哈希函数 ----
float hash(vec2 p) {
    p = fract(p * vec2(123.34, 456.21));
    p += dot(p, p + 45.32);
    return fract(p.x * p.y);
}

// ---- Value Noise ----
float noise(vec2 p) {
    vec2 i = floor(p);
    vec2 f = fract(p);
    vec2 u = f * f * (3.0 - 2.0 * f);

    float a = hash(i + vec2(0.0, 0.0));
    float b = hash(i + vec2(1.0, 0.0));
    float c = hash(i + vec2(0.0, 1.0));
    float d = hash(i + vec2(1.0, 1.0));

    return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}

// ---- FBM（分形布朗运动） ----
#define OCTAVES 5

float fbm(vec2 p) {
    float value = 0.0;
    float amplitude = 0.5;
    float frequency = 1.0;

    for (int i = 0; i < OCTAVES; i++) {
        value += amplitude * noise(p * frequency);
        frequency *= 2.0;
        amplitude *= 0.5;
    }
    return value;
}

// ---- 主函数 ----
void main() {
    vec2 uv = gl_FragCoord.xy / u_resolution;

    // 调整纵横比，使噪点不被拉伸
    uv.x *= u_resolution.x / u_resolution.y;

    // 基础噪点参数
    float scale = 4.0;           // 频率缩放
    float speed = 0.3;           // 动画速度

    // 随时间缓慢移动，产生流动效果
    vec2 pos = uv * scale + vec2(u_time * speed, 0.0);

    // 获取噪点值
    float n = fbm(pos);

    // 可选：域扭曲（让效果更丰富）
    // float n = fbm(pos + fbm(pos + fbm(pos)));

    // 使用噪点值生成渐变色
    vec3 color1 = vec3(0.1, 0.2, 0.5);  // 深蓝
    vec3 color2 = vec3(0.8, 0.9, 1.0);  // 浅蓝/白

    vec3 color = mix(color1, color2, n);

    gl_FragColor = vec4(color, 1.0);
}
```

---

## ✅ 最佳实践（正确示例）

### 1. 使用抗锯齿的噪点边界

```glsl
// ✅ 正确：使用 smoothstep 制作柔和边界
float n = noise(pos * 10.0);
// 制作"斑点"效果：用 smoothstep 消除锯齿
float spot = smoothstep(0.3, 0.5, n);
gl_FragColor = vec4(vec3(spot), 1.0);
```

### 2. 时间动画的正确写法

```glsl
// ✅ 正确：使用独立的 uniform 变量传入时间
// JavaScript 端：material.uniforms.u_time.value = clock.getElapsedTime();
uniform float u_time;

void main() {
    vec2 uv = gl_FragCoord.xy / u_resolution;
    // 时间只影响偏移量，不影响缩放
    vec2 pos = uv * 3.0 + vec2(u_time * 0.1);
    float n = noise(pos);
    // ...
}
```

### 3. 多层效果组合

```glsl
// ✅ 正确：噪点用于控制颜色混合
float n = fbm(uv * 5.0);
// 用噪点值在多个颜色之间插值
vec3 colorA = vec3(0.1, 0.3, 0.6);  // 冷色调
vec3 colorB = vec3(0.9, 0.6, 0.2);  // 暖色调
vec3 color = mix(colorA, colorB, n);
```

### 4. 高频数值稳定性

```glsl
// ✅ 正确：使用无 sin 的哈希函数，跨平台更稳定
float hash(vec2 p) {
    vec3 p3 = fract(vec3(p.xyx) * 0.1031);
    p3 += dot(p3, p3.yzx + 33.33);
    return fract((p3.x + p3.y) * p3.z);
}
```

---

## ❌ 常见错误用法

### 1. 在循环中使用非常量次数

```glsl
// ❌ 错误：GLSL 不允许动态循环次数
for (int i = 0; i < someVariable; i++) {  // 编译错误！
    // ...
}

// ✅ 正确：使用 const 或 #define 定义固定次数
#define OCTAVES 5
for (int i = 0; i < OCTAVES; i++) {
    // ...
}
```

**原因**：GPU 的并行架构要求每个像素执行完全相同的指令路径，变量循环次数会导致无法并行化。

### 2. 没有考虑宽高比

```glsl
// ❌ 错误：直接使用 UV 坐标，在非正方形画布上噪点被拉伸
vec2 uv = gl_FragCoord.xy / u_resolution;
float n = noise(uv * 5.0);  // 画面被横向拉伸

// ✅ 正确：修正宽高比
vec2 uv = gl_FragCoord.xy / u_resolution;
uv.x *= u_resolution.x / u_resolution.y;  // 保持等比
float n = noise(uv * 5.0);
```

### 3. 噪点缩放不当导致锯齿

```glsl
// ❌ 错误：高频噪点直接做硬阈值，产生严重锯齿
float n = noise(uv * 50.0);
float spot = step(0.5, n);  // 硬边缘，锯齿严重
gl_FragColor = vec4(vec3(spot), 1.0);

// ✅ 正确：用 smoothstep 做软边缘
float n = noise(uv * 50.0);
float spot = smoothstep(0.4, 0.6, n);  // 过渡带消除锯齿
gl_FragColor = vec4(vec3(spot), 1.0);
```

### 4. 在不该用分支的地方用 if

```glsl
// ❌ 错误：GPU 并行架构中 if/else 会降低性能
if (noiseValue > 0.5) {
    color = vec3(1.0, 0.0, 0.0);
} else {
    color = vec3(0.0, 0.0, 1.0);
}

// ✅ 正确：使用 mix 或 smoothstep 做无分支选择
color = mix(vec3(0.0, 0.0, 1.0), vec3(1.0, 0.0, 0.0), step(0.5, noiseValue));
// 或者更平滑的过渡
color = mix(vec3(0.0, 0.0, 1.0), vec3(1.0, 0.0, 0.0), smoothstep(0.4, 0.6, noiseValue));
```

### 5. 在 Shader 内部计算常量

```glsl
// ❌ 错误：每个像素重复计算相同值，浪费 GPU 性能
void main() {
    float pi = 3.14159265359;
    vec2 offset = vec2(sin(pi / 4.0), cos(pi / 4.0));
    // ...
}

// ✅ 正确：在 CPU 端计算常量，通过 uniform 传入
// JavaScript: material.uniforms.u_offset.value = new THREE.Vector2(0.707, 0.707);
uniform vec2 u_offset;
```

---

## 七、进阶：噪点的实际应用

### 云朵效果

```glsl
vec2 uv = gl_FragCoord.xy / u_resolution;
uv.x *= u_resolution.x / u_resolution.y;
float n = fbm(uv * 2.0 + u_time * 0.05);
// 云朵：FBM 值高于 0.5 的部分
float cloud = smoothstep(0.4, 0.7, n);
vec3 skyColor = mix(vec3(0.4, 0.6, 1.0), vec3(1.0), cloud);
gl_FragColor = vec4(skyColor, 1.0);
```

### 水墨/大理石纹理

```glsl
vec2 uv = gl_FragCoord.xy / u_resolution;
float n = fbm(uv * 3.0);
// 用正弦波扭曲噪点，产生大理石纹理
float marble = sin(uv.x * 10.0 + n * 5.0) * 0.5 + 0.5;
gl_FragColor = vec4(vec3(marble * 0.8), 1.0);
```

### 域扭曲（Domain Warping）—— 水流/熔岩

```glsl
vec2 uv = gl_FragCoord.xy / u_resolution;
float t = u_time * 0.1;
// 两层 FBM 嵌套：噪点坐标本身被噪点扭曲
float n = fbm(uv * 3.0 + vec2(
    fbm(uv * 2.0 + t),
    fbm(uv * 2.0 + t + 1.0)
));
```

---

## ⚠️ 边界情况和注意事项

1. **精度问题**：`sin()` 为基础的哈希函数在某些旧款 GPU 上可能出现精度不足（带状条纹）。跨平台场景建议使用无 sin 的哈希实现。

2. **八度数量限制**：FBM 的八度数建议不超过 6~8。过多八度会显著降低性能，且高频细节人眼难以察觉。

3. **负值处理**：Perlin Noise 返回值范围在 `[-1, 1]`，Value Noise 在 `[0, 1]`。使用 Perlin Noise 时通常需要 `n * 0.5 + 0.5` 归一化再用于颜色。

4. **性能优化**：移动端建议八度数 `≤ 4`，桌面端 `≤ 8`。在循环中尽量减少向量运算，能简化为标量尽量简化。

5. **屏幕拉伸**：始终在 UV 坐标中修正宽高比（`uv.x *= u_resolution.x / u_resolution.y`），否则圆形噪点在不同比例的屏幕上会被拉伸成椭圆。

6. **重复纹理（Tiling）**：如需生成无缝平铺纹理，需要对坐标做取模处理，并确保网格边界处连续。

---

## 推荐学习路径

### 学习路线

1. **入门**：[The Book of Shaders](https://thebookofshaders.com/)（中文） → 读完第 1~11 章
2. **实践**：[ShaderToy](https://www.shadertoy.com/) 上阅读和修改他人的噪点代码
3. **进阶**：Inigo Quilez 的 [博客文章](https://iquilezles.org/) 关于 Noise 的系列
4. **工程化**：在 Three.js 中结合 ShaderMaterial 使用噪点

### 关键学习资源优先级

| 资源 | 类型 | 优先级 |
|------|------|--------|
| [The Book of Shaders](https://thebookofshaders.com/) | 在线书籍（有中文版） | ⭐⭐⭐ |
| [ShaderToy](https://www.shadertoy.com/) | 在线编辑器+海量示例 | ⭐⭐⭐ |
| [Inigo Quilez 个人网站](https://iquilezles.org/) | 技术博客 | ⭐⭐ |
| [MDN: GLSL Shaders](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders) | 官方文档 | ⭐⭐ |
| [shader-learn.com](https://www.shader-learn.com) | 交互式学习平台 | ⭐⭐ |

---

## 参考资源

- [The Book of Shaders - Noise 章节（中文版）](https://thebookofshaders.com/11/?lan=ch) — 最推荐的入门资料
- [The Book of Shaders - Cellular Noise 章节](https://thebookofshaders.com/12/) — Worley 噪声进阶
- [MDN: GLSL Shaders](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders) — 官方技术参考
- [shader-learn.com - Noise Functions](https://www.shader-learn.com/learn/noise/noise-functions) — 交互式学习
- [Inigo Quilez - Gradient Noise](https://www.shadertoy.com/view/XdXGW8) — Perlin Noise 的 ShaderToy 实现
- [MiniMax-AI skills - Procedural Noise](https://github.com/MiniMax-AI/skills/blob/main/skills/shader-dev/techniques/procedural-noise.md) — 程序化噪声技术参考
- [Jam3 WebGL Shader Intro](https://github.com/Experience-Monks/jam3-lesson-webgl-shader-intro) — WebGL Shader 入门教程
- [GLSL 着色器入门到实战](https://xie.infoq.cn/article/699b2b9333623ae8c95a99cce) — 中文实操案例

---

## 本类问题推荐查询路径

1. **Shader 基础概念**：优先查阅 [The Book of Shaders](https://thebookofshaders.com/)（官方在线书籍，有完整中文版）
2. **GLSL 语法/API 参考**：优先查阅 [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders) 或 [Khronos OpenGL 参考](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL))
3. **具体噪点算法实现**：优先查找 ShaderToy 上 Inigo Quilez、patriciogv 等作者的代码，或 GitHub 上的 [shader-dev skills](https://github.com/MiniMax-AI/skills/tree/main/skills/shader-dev)
4. **Three.js 集成**：查阅 [Three.js ShaderMaterial 文档](https://threejs.org/docs/#api/en/materials/ShaderMaterial) 和官方示例
5. **性能优化**：关注移动端 vs 桌面端的差异，查阅 WebGL 最佳实践（来自 Google 或 Mozilla）
