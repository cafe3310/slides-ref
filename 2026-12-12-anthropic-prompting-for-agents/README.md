---
title: Prompting for Agents | Code w/ Claude（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/XSZP9GhhuAc"
  - "manifest.json"
---

# Prompting for Agents | Code w/ Claude

## 原始来源

- 原视频标题：Prompting for Agents | Code w/ Claude
- 发布频道：Anthropic
- 原始链接：https://youtu.be/XSZP9GhhuAc
- 视频发布日期：2025-07-31
- 视频时长：29:27
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[0, 0, 1920, 1080]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：Code w/ Claude 主题演讲。全程提取直出 1920×1080 幻灯片（双栏清单、四列矩阵表、JSON 工具定义分栏、三栏评测终端卡片等），过滤 Console 实操演示与舞台镜头。

## 收录内容（17 页 / 17 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m04s.png](./01_t00m04s.png) — [00:04](https://youtu.be/XSZP9GhhuAc?t=4)
- [02_t00m50s.png](./02_t00m50s.png) — [00:50](https://youtu.be/XSZP9GhhuAc?t=50)
- [03_t01m05s.png](./03_t01m05s.png) — [01:05](https://youtu.be/XSZP9GhhuAc?t=65)
- [04_t01m24s.png](./04_t01m24s.png) — [01:24](https://youtu.be/XSZP9GhhuAc?t=84)
- [05_t01m33s.png](./05_t01m33s.png) — [01:33](https://youtu.be/XSZP9GhhuAc?t=93)
- [06_t02m12s.png](./06_t02m12s.png) — [02:12](https://youtu.be/XSZP9GhhuAc?t=132)
- [07_t02m38s.png](./07_t02m38s.png) — [02:38](https://youtu.be/XSZP9GhhuAc?t=158)
- [08_t04m19s.png](./08_t04m19s.png) — [04:19](https://youtu.be/XSZP9GhhuAc?t=259)
- [09_t06m52s.png](./09_t06m52s.png) — [06:52](https://youtu.be/XSZP9GhhuAc?t=412)
- [10_t15m56s.png](./10_t15m56s.png) — [15:56](https://youtu.be/XSZP9GhhuAc?t=956)
- [11_t16m50s.png](./11_t16m50s.png) — [16:50](https://youtu.be/XSZP9GhhuAc?t=1010)
- [12_t17m25s.png](./12_t17m25s.png) — [17:25](https://youtu.be/XSZP9GhhuAc?t=1045)
- [13_t20m18s.png](./13_t20m18s.png) — [20:18](https://youtu.be/XSZP9GhhuAc?t=1218)
- [14_t21m03s.png](./14_t21m03s.png) — [21:03](https://youtu.be/XSZP9GhhuAc?t=1263)
- [15_t23m49s.png](./15_t23m49s.png) — [23:49](https://youtu.be/XSZP9GhhuAc?t=1429)
- [16_t26m10s.png](./16_t26m10s.png) — [26:10](https://youtu.be/XSZP9GhhuAc?t=1570)
- [17_t29m25s.png](./17_t29m25s.png) — [29:25](https://youtu.be/XSZP9GhhuAc?t=1765)
