# The Periodic Table of Gemini

![The Periodic Table of Gemini Cover](./assets/cover.png)

> **在线预览 (Live Demo)**：**[https://originjinmu.github.io/periodic-table-of-gemini/](https://originjinmu.github.io/periodic-table-of-gemini/)**  
> **完整数据文档**：[118 元素全整理 Markdown 文档](./periodic_table_of_gemini.md)

## 项目简介

**The Periodic Table of Gemini** 是对 Google Gemini 网页版隐藏彩蛋 **The Periodic Table of Gemini** 的完整致敬与交互式开源还原（长按或连续点击模型选择器触发）。页面以暗夜霓虹视觉呈现全部 **118 个化学元素**，高亮还原 **6 大 Gemini 模型（含 Helium NEW · Argon 已退役）**（`H`、`C`、`Ne`、`Ar`、`K`）与截图原文中的 **50 Sn（Tin）** 条目，并提供中英双语切换、实时检索、类别筛选与长按彩蛋波浪动效。

---

## 6 大 Gemini 模型（H / He / C / Ne / Ar / K）

| 序数 | 符号 | 元素 | 对应模型 / 彩蛋 | 状态 | 定位与特点 |
| :---: | :---: | :--- | :--- | :---: | :--- |
| 1 | **H** | Hydrogen · 氢 | **Gemini 4 Hydrogen** | 在役 | 快速日常主力与高频编码（已由 Helium 接棒升级），约 165–170 tok/s，API `$1.50/$7.50` |
| 2 | **He** | Helium · 氦 | **Gemini Helium** | **NEW** | 2026-12-18 发布，Hydrogen 超高速继承者，约 251 tok/s，1M 上下文，5 档思考，API `$1.50/$7.50`（Batch `$0.75/$3.75`） |
| 6 | **C** | Carbon · 碳 | **Gemini 4 Carbon** | 在役 | 深度推理与长周期任务旗舰，1M 上下文，标准价 `$4/$20`（已承接 Argon 路由） |
| 10 | **Ne** | Neon · 氖 | **Gemini 4 Neon** | 在役 | 复杂工程、代码智能体与科学工作中坚，约 110 tok/s，API `$3/$15` |
| 18 | **Ar** | Argon · 氩 | **Gemini 4 Argon** | **已退役** | 2026-12-15 正式退役（12-01 弃用），现有 API 请求自动路由至 Carbon |
| 19 | **K** | Potassium · 钾 | **Nano Banana** | 彩蛋 | 图像模型彩蛋，因香蕉富含钾元素而被藏在 K 的位置 |

> **官方截图原文保留**：**50 Sn（Tin · 锡）** 完整保留截图原文标签 `Bronze age - CuSn` 与英文介绍 `"Just 12% tin in copper launched the Bronze Age — Latin 'stannum' gives Sn."`；其余元素结合同样的一句话化学科普 / 词源彩蛋风格整理为中英双语。

---

## 功能亮点

- **完整 18 列标准周期表布局**：涵盖 1–118 号全部元素与镧系（57–71）、锕系（89–103）独立分组，支持悬浮即时预览与点击锁定详情。
- **6 大 Gemini 模型主题联动**：收录 `H`（Hydrogen）、`He`（**Helium · NEW**）、`C`（Carbon）、`Ne`（Neon）、`Ar`（**Argon · 已退役→Carbon**）、`K`（Nano Banana），快捷键 `1`–`6` 一键切换，**长按顶部模型选择器**重现彩蛋波浪解锁动效。
- **5 种页面材质风格**：支持 **夜幕霓虹 (`obsidian`)**、**磨砂玻璃 (`frosted`)**、**珍珠贝母 (`pearl`)**、**深海极光 (`aurora`)** 与 **极简纸感 (`paper`)**，自动记忆用户偏好。
- **Web Audio 合成音效（可开关）**：零外部音频依赖，悬浮时按原子序数演奏轻柔五声音阶风铃，切换模型播放专属和弦，波浪彩蛋触发琶音；顶部一键 **音效 / 静音** 切换。
- **景深立体 3D 视差（可开关）**：鼠标移动时整个周期表呈现细腻 3D 倾角与动态高光反射，聚焦元素在 Z 轴抬升锐化，远处元素呈现光学径向景深虚化（自动适配 `prefers-reduced-motion`）。
- **中英双语 / 检索 / 筛选 / 零依赖**：支持 `双语` / `EN` / `中文` 实时切换、即时搜索（快捷键 `/`）、10 大元素类别筛选，全量代码与数据内置于单文件 `index.html`，可直接部署至 GitHub Pages。

---

## 版本迭代历史 (Changelog)

仓库保留了每一个制作阶段的独立提交与 Git Tag，方便回溯体验：

| 版本 Tag | 说明 |
| :---: | :--- |
| **`v2.5`** | **清晰度与性能优化**：移除景深模式下导致字糊的 CSS `blur()`，改用锐利层级缩放 + 阴影 + 透明度营造景深立体；移除 118 个小方块上的 `backdrop-filter` 与大面积 `filter: blur(78px)` 光球，改用零滤镜径向渐变与 `rAF` 节流，大幅提升帧率 |
| **`v2.4`** | 最终视觉打磨、移动端 6 模型网格与材质切换适配、README 文档完善 |
| **`v2.3`** | 新增 **景深立体 3D**（视差倾角 + 动态高光 + 径向光学景深虚化 + 顶部开关） |
| **`v2.2`** | 新增 **Web Audio 合成音效引擎**（五声音阶风铃 / 模型专属和弦 / 波浪琶音 + 静音开关） |
| **`v2.1`** | 新增 **5 种页面材质主题**（夜幕霓虹 / 磨砂玻璃 / 珍珠贝母 / 深海极光 / 极简纸感） |
| **`v2.0`** | 更新 Gemini 模型数据：新增 **2 He · Gemini Helium**（2026-12-18），标注 **18 Ar · Argon** 已退役并路由至 Carbon，快捷键扩至 `1`–`6` |
| **`v1.0`** | 初始开源版本：118 元素交互周期表 × 5 大 Gemini 彩蛋模型 |

---

## GitHub Pages 部署步骤

1. **Fork 或克隆本仓库** 到你的 GitHub 账号下。
2. 进入仓库页面，点击顶部的 **Settings（设置）** 选项卡。
3. 在左侧菜单中选择 **Pages**。
4. 在 **Build and deployment** 下的 **Source** 中选择 `Deploy from a branch`。
5. 在 **Branch** 下拉菜单中选择 `main` 分支及 `/ (root)` 目录，点击 **Save** 保存。
6. 等待 1–2 分钟部署完成后，即可通过 `https://<你的用户名>.github.io/periodic-table-of-gemini/` 访问。

---

## 作者与贡献者

| 头像 | 角色 | 名称 | 主页 / 联系 |
| :---: | :--- | :--- | :--- |
| — | **作者 (Author)** | **OriginJinMu** | [@OriginJinMu](https://github.com/OriginJinMu) |
| <img src="./assets/gemini-avatar.jpg" width="48" height="48" alt="Gemini Avatar" /> | **共同作者 (Co-author)** | **Gemini** | `gemini@google.com` |
