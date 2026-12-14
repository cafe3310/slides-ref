---
title: Reef × Northfold × Orthographic 综合样式指南与图表模板（2026-10）
date created: 2026-12-13 16:15
creator: cafe3310 与 Coding Agent 协作生成
background: 将 projects/openslides/slides/2026-10-style-guide 整套 12 页样式参考 Deck 导出为 1920×1080 截图与单页离线 HTML，收纳至 style-reference 作为跨项目可直接查阅的版式与图表资产，原 Deck 保持不动。
references:
  - "cafe3310/slides-src: projects/openslides/slides/2026-10-style-guide"
---

# Reef × Northfold × Orthographic 综合样式指南与图表模板（2026-10）

## 原始来源

- 来源 Deck：`projects/openslides/slides/2026-10-style-guide`（`[2026-10-14] Style Guide — Reef × Northfold × Orthographic (-样式参考)`）
- 抽取页码：全套 12 页（`CoverPage` 至 `BenchmarkTablePage`）
- 原始创作日期：2026-10-14（原 Deck 未作删除，仍保留在 `projects/openslides/slides/` 的「样式与版式参考」分组中）

## 创建方式

- 2026 年 12 月 13 日通过本地 `open-slide` 预览路由（`/s/2026-10-style-guide/preview?p=1..12`）在 1920×1080 Headless Chrome 下等待 Google Fonts（`Spectral`、`Spectral SC`、`Geist Mono`、`STIX Two Math`）加载完成后逐页截取 12 张 PNG 至 `screenshots/`。
- 同步提取渲染 DOM 与 `--osd-*` Design Tokens 打包为单文件离线 HTML（`html-export/reef-northfold-style-guide.html`），支持直接双击浏览器离线翻阅，使用方向键或 `#p=1..12` 切页，并通过 `file://` 逐页截图校验确认还原一致。

## 收录内容

- `screenshots/`（12 张 1920×1080 PNG）：
  - `01-cover.png`：Editorial Rigor & Orthographic Clarity 封面与三层细线轴测图
  - `02-design-system.png`：7 色板（`#FBFAF6` / `#161514` / `#1A4B7A` / `#D95F3B` 等）、Spectral + Geist Mono + STIX Two Math 字体搭配与 12 列瑞士网格规范
  - `03-kpi-glance.png`：Northfold Q3 四列 KPI 概览、微缩柱条与 Reef 规格参数表
  - `04-trajectory-chart.png`：9 列面积折线趋势图、虚线基线、引线标注与 3 列侧边统计栏
  - `05-waterfall-bridge.png`：方差瀑布桥图（实色总计柱、深蓝/珊瑚增减步阶与 45° 斜线阴影）
  - `06-horizon-scatter.png`：METR 任务时长对数散点图、95% 置信区间须线与人类基准参考带
  - `07-ortho-cross-section.png`：正交工程剖面图（尺寸标尺、虚线传播弧与 `(a)`–`(e)` 标注）
  - `08-pipeline-stages.png`：6 阶段处理流水线（每步内嵌 180×78 细线 SVG 技术符号）
  - `09-split-loop.png`：左右暖纸/暖石分栏 + 4 张白卡环形迭代箭道图
  - `10-protocol-blocks.png`：协议堆叠色块与花括号标注 + 右侧赤陶聚焦说明卡
  - `11-effort-tiers.png`：5 档算力/投入强度条形卡 + 终端-云端-移动端线框拓扑
  - `12-benchmark-table.png`：三线学术基准对照表 + 行内横向进度条与底部注脚
- `html-export/reef-northfold-style-guide.html`：单文件离线可翻页 HTML（200 KB）
