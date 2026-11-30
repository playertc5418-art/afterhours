<p align="center">
<a href="README.md"><img src="docs/readme/language-en.svg" alt="Read in English" height="28" /></a>
<a href="README.zh-CN.md"><img src="docs/readme/language-zh-active.svg" alt="简体中文 — 当前语言" height="28" /></a>
</p>

<h1 align="center">AFTERHOURS</h1>

<p align="center"><strong>Ideas take shape after dark.</strong><br />入夜，让想法成形。一个可以走进去的作品集，一间实时图形工坊。</p>

<p align="center"><a href="https://playertc5418-art.github.io/afterhours/"><strong>进入夜间工坊 ↗</strong></a> · <a href="docs/TECHNIQUES.zh-CN.md">技术索引</a> · <a href="docs/ENGINEERING.zh-CN.md">工程笔记</a> · <a href="docs/CREDITS.zh-CN.md">来源与署名</a></p>

<p align="center"><a href="https://playertc5418-art.github.io/afterhours/"><img src="docs/readme/cover-v2-motion.webp" alt="进入 AFTERHOURS：夜间建筑成为作品集入口" /></a></p>

建筑就是菜单。走进房间，选中物件，进入它背后的项目故事。工坊的另一侧，文字可以被搅动，粒子会改变形状，小世界还有自己的天气与声音。

**[在线体验 ↗](https://playertc5418-art.github.io/afterhours/) · [观看封面录屏](docs/readme/cover-v2.gif)**

## 工坊里有什么

[![AFTERHOURS 六个实录画面：建筑、流场、粒子、奇点、失重文字与小间](docs/readme/overview-v4.webp)](docs/TECHNIQUES.zh-CN.md)

[空间导航](#spatial-navigation) · [流体文字](#fluid-typography) · [GPU 粒子](#particle-morphing) · [更多实验](#experiments) · [幕后工程](#engineering)

## 三个值得近看的地方

<a id="spatial-navigation"></a>

### 房间成为导航

[![空间导航：进入房间、检视物件、返回总览](docs/readme/navigation-v2-preview.webp)](docs/readme/navigation-v2.gif)

点击房间检视空间，再选中物件进入章节。返回时仍能找到自己在建筑里的位置。

射线代理让命中区域与场景透视一致。`overview → entering → inspecting → handoff` 分开处理，相机、滚动与 DOM 焦点随状态协调；拖拽阈值区分环视与选中，返回按钮和 Escape 提供退出路径。

[▶ 观看完整路径](docs/readme/navigation-v2.gif) · [动手体验 ↗](https://playertc5418-art.github.io/afterhours/) · [查看实现](docs/ENGINEERING.zh-CN.md#空间导航)

<a id="fluid-typography"></a>

### 可以搅动的文字

<p align="center"><a href="docs/readme/fluid-v2.gif"><img src="docs/readme/fluid-v2-motion.webp" alt="概念流场与真实浏览器中的流体文字效果" /></a></p>

指针经过，字形弯曲，颜色通道分离；松开后，扰动慢慢平息。

两张半浮点 render target 交替读写，每次更新搬运上一帧速度场，再注入指针推力；显示着色器读取流场来偏移 UV。桌面流场网格为 `256 × 144`，与显示分辨率分开。这里使用简化流场，缺少所需浮点渲染目标时回退到解析式涟漪。

[▶ 观看动效](docs/readme/fluid-v2.gif) · [动手体验 ↗](https://playertc5418-art.github.io/afterhours/#lab) · [查看实现](docs/ENGINEERING.zh-CN.md)

<a id="particle-morphing"></a>

### 同一批粒子，不同的形体

<p align="center"><a href="docs/readme/particles-v2.gif"><img src="docs/readme/particles-v2-motion.webp" alt="GPU 粒子变形实录，配合目标形体与冲击波说明" /></a></p>

让 `CODE` 变成 `FORM`，再变成雕塑。用指针推开粒子，或向整个点云发出一次冲击。

目标点位与随机种子保存在顶点缓冲属性里。顶点着色器计算错峰插值、指针排斥和冲击波，CPU 更新 uniform，不必逐帧重建和上传全部坐标。采样与缓冲创建仍在准备阶段完成；桌面配置为 `10,000` 颗粒子，移动分支为 `4,200` 颗。

[▶ 观看形体切换](docs/readme/particles-v2.gif) · [动手体验 ↗](https://playertc5418-art.github.io/afterhours/#lab) · [查看实现](docs/ENGINEERING.zh-CN.md)

<a id="experiments"></a>

## 更多实验，各有各的规则

<table>
<tr>
<td width="50%" valign="top">
<a id="singularity"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/blackhole/"><img src="docs/readme/singularity-gallery-v4.webp" alt="奇点：发光的吸积盘" width="100%" /></a>
<h3>奇点 · SINGULARITY</h3>
<p>弯曲的光，随距离变化的声音。原生 WebGL、自定义 GLSL 与 Web Audio 构成黑洞的艺术近似。</p>
<p><a href="docs/readme/singularity-v2.gif">▶ 动图</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/blackhole/">体验 ↗</a></p>
</td>
<td width="50%" valign="top">
<a id="gravity-off"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/gravity-off/"><img src="docs/readme/gravity-gallery-v4.webp" alt="失重文字：字母进入物理场景" width="100%" /></a>
<h3>失重 · GRAVITY OFF</h3>
<p>释放字母、拖动，再拼回构图。Three.js 字形结合 Rapier 刚体，以固定物理步长模拟运动。</p>
<p><a href="docs/readme/gravity-v2.gif">▶ 动图</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/gravity-off/">体验 ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a id="xiaojian"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/xiaojian/"><img src="docs/readme/xiaojian-gallery-v4.webp" alt="小间：春日微缩场景" width="100%" /></a>
<h3>小间 · XIAOJIAN</h3>
<p>天气、光照与声音组成小世界。React 外壳协调独立场景、有界缓存、暂停与资源释放。</p>
<p><a href="docs/readme/xiaojian-v2.gif">▶ 动图</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/xiaojian/">体验 ↗</a></p>
</td>
<td width="50%" valign="top">
<a id="image-reveal"></a>
<a href="https://playertc5418-art.github.io/afterhours/#lab"><img src="docs/readme/reveal-gallery-v4.webp" alt="图像由噪波与半色调逐步显影" width="100%" /></a>
<h3>信号 → 图像</h3>
<p>亮度决定点阵，扫描前沿让噪波变成照片，指针透镜在局部叠加折射与色散。</p>
<p><a href="docs/readme/reveal-v2.gif">▶ 动图</a> · <a href="https://playertc5418-art.github.io/afterhours/#lab">体验 ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a id="material-study"></a>
<a href="https://playertc5418-art.github.io/afterhours/#lab"><img src="docs/readme/materials-gallery-v4.webp" alt="从表面与结构观察同一个形体" width="100%" /></a>
<h3>一个形体 / 五种状态</h3>
<p>实体、线框、切片、点云与 X 光。不同表示同步接收形变与剖切参数。</p>
<p><a href="docs/readme/materials-v2.gif">▶ 动图</a> · <a href="https://playertc5418-art.github.io/afterhours/#lab">体验 ↗</a></p>
</td>
<td width="50%" valign="top">
<h3>继续拆解</h3>
<p>每个实验都保留了详细讲解、录屏与实现边界，可以沿着效果继续了解方法。</p>
<p><a href="docs/TECHNIQUES.zh-CN.md">浏览九项技术 →</a></p>
<p><a href="docs/ENGINEERING.zh-CN.md">阅读工程笔记 →</a></p>
<p><a href="docs/CREDITS.zh-CN.md">查看上游作品与来源 →</a></p>
</td>
</tr>
</table>

<a id="engineering"></a>

## 第一帧之前

<a id="shared-renderer"></a>

### 开场与主站如何交接

<p align="center"><a href="docs/readme/handoff-v3-zh.svg"><img src="docs/readme/handoff-v3-zh.webp" alt="两个场景共享一个渲染器与画布，分三步完成交接" width="620" /></a></p>

`RenderHost` 为开场和主站创建同一个渲染器与画布。主场景先做预热绘制，再由道路覆盖，因此浏览器仍呈现道路；进入首页时移动已有画布，并恢复主场景渲染配置。独立作品各自维护运行时。

其他准备工作包括：Worker 拉取和解压环境数据，分批编译着色器，在小视口执行绘制预热，再按真实任务进度决定揭幕。GPU 上传仍在主线程完成，请求保留取消与回退路径。

[▶ 交接动画](docs/readme/handoff-v3-zh.gif) · [静态示意图](docs/readme/handoff-v3-zh.svg) · [准备流程图](docs/readme/preparation-v2.svg) · [工程讲解与简化代码](docs/ENGINEERING.zh-CN.md)

## 运行、学习与参与

当前仓库提供**静态发布文件与说明文档**。在本地查看发布版本：

```sh
git clone https://github.com/playertc5418-art/afterhours.git
cd afterhours
python -m http.server 8000
```

在支持 WebGL 的浏览器中打开 `http://localhost:8000/`；部分系统使用 `python3` 或 `py`。这会启动现成的发布文件，不会重建完整 TypeScript 开发工程。

欢迎提交设备反馈、可复现的问题、文档修正与实验想法。查看[贡献指南](CONTRIBUTING.zh-CN.md)，或前往 [Issues](https://github.com/playertc5418-art/afterhours/issues)。工程笔记提供简化代码与取舍，技术索引保留完整的图文讲解。

## 使用的工具，借鉴的工作

| 领域 | 工具 |
| --- | --- |
| 页面与空间交互 | React · TypeScript · Vite · Three.js · GSAP · Lenis |
| 图形与资源准备 | GLSL · WebGL · Worker · transferable ArrayBuffer |
| 独立世界 | 奇点的原生 WebGL · 失重文字的 Rapier · Web Audio |

开场道路与光轨改编自 **David Haz / React Bits 的 [Hyperspeed](https://github.com/DavidHDev/react-bits/blob/e12c22192ac7b4b452c5e2feb9b586d74765d696/src/content/Backgrounds/Hyperspeed/Hyperspeed.jsx)**，沿用锁定版本的 MIT + Commons Clause 条款。库、材质、字体与录音各有作者及许可。[来源与署名](docs/CREDITS.zh-CN.md)记录了原作、本地改动与声明，也包含 Scott Buckley 的 *Meanwhile* 和 NASA/Chandra 声化素材。

完整开发源码尚未包含在本仓库中，整站也没有统一的开源许可证；复用前请核对对应内容的授权。

<details>
<summary>预览与兼容性说明</summary>

封面、流体、粒子与渲染器交接使用轻量动画 WebP。展廊图片链接到在线体验，并另有 GIF 入口。录屏中配有概念示意，图示并非运行监控，抽帧动画也不用于测量帧率。

触屏布局、减少动态与 WebGL 回退均已实现。记录的验收覆盖 Windows Chromium 与手机尺寸模拟，不代表全部真机或 Safari 版本。智盾 SOC、HEMW 与 CodeEdu–Trace 为项目故事，其后端与模型不在 GitHub Pages 中运行。

</details>
