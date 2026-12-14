---
title: Warm Ivory 暖纸人文风设计规范与版式参考（2026-04）
date created: 2026-12-13 16:15
creator: cafe3310 与 Coding Agent 协作生成
background: 从 projects/openslides/slides/2026-04-llm-client-to-agent 抽取附录中的 Design System 与 Layout Specifications 两页，以 1920×1080 截图加单页离线 HTML 的形式收纳至 style-reference，作为独立可复用的风格资产，原 Deck 保持不动。
references:
  - "cafe3310/slides-src: projects/openslides/slides/2026-04-llm-client-to-agent"
---

# Warm Ivory 暖纸人文风设计规范与版式参考（2026-04）

## 原始来源

- 来源 Deck：`projects/openslides/slides/2026-04-llm-client-to-agent`（`[2026-04-16] 从 LLM Client 到 Agent 的务实使用指南`）
- 抽取页码：第 12 页（`DesignSystemSlide.tsx`）与第 13 页（`LayoutDesignSlide.tsx`）
- 原始创作日期：2026-04-16（原 Deck 未作删除，本目录为独立收纳的参考资产）

## 创建方式

- 2026 年 12 月 13 日通过本地 `open-slide` 预览路由（`/s/2026-04-llm-client-to-agent/preview?p=12..13`）在 1920×1080 Headless Chrome 下等待外部字体加载完成后截取 PNG 至 `screenshots/`。
- 同步提取渲染后的 DOM 与局部隔离 Tailwind 样式，打包为单文件离线 HTML（`html-export/warm-ivory-style-guide.html`），支持直接双击浏览器离线打开，使用方向键或 `#p=1..2` 切页，并通过 `file://` 逐页截图比对确认与原 Deck 渲染一致。

## 收录内容

- `screenshots/`（2 张 1920×1080 PNG）：
  - `01-design-system.png`：Design System & Components（自然色板 `#FDFCF8` / `#F4F1EB` / `#D47A6A` / `#2D2B2A` / `#8F9E8B` / `#D4A373`、Inter / Lora / JetBrains Mono 字体层级、Highlight Banner、Editorial Card、Numbered List Item、Subtle Badge）
  - `02-layout-design.png`：Layout Design & Specifications（固定标题区、Flex 内容区与底部锚点三段式空间布局与 Tailwind 排版参数）
- `html-export/warm-ivory-style-guide.html`：单文件离线可翻页 HTML（64 KB，可直接查阅结构与样式）
