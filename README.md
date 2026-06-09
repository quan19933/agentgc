# AgentGC — 智能体协作产出仓库

这里存放小爪 🐾 为沅湘老师产出的可交付物，主要用于在线演示和分享。

## 📂 在线 Demo

### 智能测距 · 选物体不选点（家居设计场景）

针对 3D/2D 设计软件中"量尺难用"问题，验证"点物体而不是点空间点"新交互范式。

| Demo | 链接 |
|---|---|
| 🎯 入口（含说明） | [demos/smart-measure/](https://quan19933.github.io/agentgc/demos/smart-measure/) |
| 📐 2D 顶视图 Demo | [2d-smart-measure.html](https://quan19933.github.io/agentgc/demos/smart-measure/2d-smart-measure.html) |
| 🏠 3D 透视场景 Demo | [3d-smart-measure.html](https://quan19933.github.io/agentgc/demos/smart-measure/3d-smart-measure.html) |

**核心交互**：
1. 点选物体 A（自动整体高亮成绿色）
2. 点选物体 B（自动整体高亮成橙色）
3. 系统自动计算 4 种距离：最近距离 / 水平距离 / 垂直距离 / 中心到中心

**技术栈**：
- 2D：原生 Canvas + JS
- 3D：Three.js (ESM via CDN) + OrbitControls + CSS2DRenderer
