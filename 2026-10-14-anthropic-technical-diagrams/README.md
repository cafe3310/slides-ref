---
title: Anthropic 技术机制图与循环版式抽帧参考（graph-ref）
date created: 2026-10-14 21:48
creator: cafe3310 与 Coding Agent 协作生成
background: 制作 2026-10-20 浙大软院开源轻训营宣讲与 12 页 style-guide 模板库期间，从 Anthropic 演讲视频中抽取的 6 张纯机制图示参考帧。
references:
  - "https://www.youtube.com/@anthropic-ai"
  - "projects/2026-10-20-oss-decks/slides/style-guide/index.tsx"
---

# Anthropic 技术机制图与循环版式抽帧参考（graph-ref）

## 原始来源

- 原始来源：Anthropic 官方技术分享视频抽帧（https://www.youtube.com/@anthropic-ai）
- 首次归档项目：`projects/2026-10-20-oss-decks`（原目录 `references/graph-ref/graph-ref/`，收集时间：2026-10-14）

## 创建方式

- 从 Anthropic 技术分享视频中按关键帧截取 6 张机制图 PNG（`videoframe_*.png`），并在 `projects/2026-10-20-oss-decks/slides/style-guide/index.tsx` 第 9、10、11 页中逐一转化为了 React/SVG 可复用版式代码。

## 收录内容（6 张图片）

- `videoframe_387904.png`：左文右图分栏迭代闭环（Run eval set -> Read failures -> Change one thing -> Re-run full set）
- `videoframe_565513.png`、`videoframe_428893.png`：交错思考与工具调用堆叠执行块及右侧花括号标注
- `videoframe_59523.png`、`videoframe_985106.png`：云端会话多端拓扑线框与五档 Effort 卡片
- `videoframe_342714.png`：趋势/指标分析卡片版式
