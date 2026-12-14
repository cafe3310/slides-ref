---
title: Prussian Blue Theme Tone 普鲁士蓝理性设计系统与版式模板（2026-05）
date created: 2026-12-13 16:15
creator: cafe3310 与 Coding Agent 协作生成
background: 从 projects/openslides/slides/2026-05-shanghai-clawcon 抽取后半段 9 页 Theme Tone 设计系统与通用版式模板，以 1920×1080 截图加单页离线 HTML 的形式收纳至 style-reference，作为独立可复用的风格资产，原 Deck 保持不动。
references:
  - "cafe3310/slides-src: projects/openslides/slides/2026-05-shanghai-clawcon"
---

# Prussian Blue Theme Tone 普鲁士蓝理性设计系统与版式模板（2026-05）

## 原始来源

- 来源 Deck：`projects/openslides/slides/2026-05-shanghai-clawcon`（`[2026-05-11] 更高能效更低幻觉，让 Claw 帮你安心摸鱼`）
- 配套设计文档：`projects/openslides/docs/2026-05-shanghai-clawcon/DESIGN.md`
- 抽取页码：第 8 至 16 页（`MainTitleSlide.tsx`、`DesignGuideSlide.tsx`、`TokenGuideSlide.tsx`、`SurfaceGuideSlide.tsx`、`TwoDemosSlide.tsx`、`DiagramSlide.tsx`、`GlassPanelSlide.tsx`、`FourQuadrantsSlide.tsx`、`LayoutGuideSlide.tsx`）
- 原始创作日期：2026-05-11（原 Deck 未作删除，本目录为独立收纳的参考资产）

## 创建方式

- 2026 年 12 月 13 日通过本地 `open-slide` 预览路由（`/s/2026-05-shanghai-clawcon/preview?p=8..16`）在 1920×1080 Headless Chrome 下等待外部字体加载完成后截取 9 张 PNG 至 `screenshots/`。
- 同步提取渲染后的 DOM 与局部隔离 Tailwind 样式，打包为单文件离线 HTML（`html-export/prussian-blue-theme-tone.html`），支持直接双击浏览器离线打开，使用方向键或 `#p=1..9` 切页，并通过 `file://` 逐页像素比对确认与原 Deck 一致（`max_mae = 0.0035`）。

## 收录内容

- `screenshots/`（9 张 1920×1080 PNG）：
  - `01-main-title.png`：普鲁士蓝技术演讲封面模板（Demystifying Agents）
  - `02-design-guide.png`：Theme Tone — Rational Design（主题气质、径向环与毛玻璃叠层示范）
  - `03-token-guide.png`：Theme Tone — Design Tokens（Prussian Blue `#0B25B3`、Technical Paper `#F3F3EF`、Midnight `#111111`、Structural Gray `#E0E0DB`、Space Grotesk / SF Pro / JetBrains Mono 与 24px 最小字号约束）
  - `04-surface-guide.png`：Theme Tone — Surfaces & Materials（Glass Panel 与 Solid Panel 材质对比）
  - `05-two-demos.png`：Theme Tone — Shift in Interaction（双演示窗口 + 右侧三要点对比版式）
  - `06-diagram.png`：Theme Tone — Systematic Cohesion（反模式 vs 标准化架构双图对照版式）
  - `07-glass-panel.png`：Theme Tone — Transparent Operations（底层原始数据流 + 前景毛玻璃解析面板叠层版式）
  - `08-four-quadrants.png`：Theme Tone — Capability Matrix（四象限能力矩阵，右下普鲁士蓝高亮格）
  - `09-layout-guide.png`：Theme Tone — System Layout（左侧观点 + 右侧桌面端视频播放器分栏版式）
- `html-export/prussian-blue-theme-tone.html`：单文件离线可翻页 HTML（107 KB）
