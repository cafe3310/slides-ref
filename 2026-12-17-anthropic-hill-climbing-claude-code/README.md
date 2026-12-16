---
title: Hill climbing with Claude Code — Claude / Anthropic（视频切分幻灯片参考）
date created: 2026-12-17 13:05
creator: cafe3310 与 Coding Agent 协作生成
background: 通过 yt-dlp 下载 Claude 官方 1080p 教学视频，按全画幅 1920×1080 提取、0.5fps 全量审计与动画落点精细核对后的完整版式与 UI 演示参考集。
references:
  - "https://youtu.be/rjI-Xieb9v8"
  - "https://claude.dev/blog/automating-eval-design-and-hillclimbing/"
  - "manifest.json"
---

# Hill climbing with Claude Code

## 原始来源

- 原视频标题：Hill climbing with Claude Code
- 讲者：Delba de Oliveira（Claude Code）
- 发布频道：Claude
- 原始链接：https://youtu.be/rjI-Xieb9v8
- 配套文章：https://claude.dev/blog/automating-eval-design-and-hillclimbing/
- 视频发布日期：2026-12-15
- 视频时长：05:58
- 整理时间：2026-12-17

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频、`.info.json` 元数据与人工英文字幕（原始 `.mp4` 已留在本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 该视频为全画幅 1920×1080 动态信息图与 Claude Code 桌面端界面演示，无黑边与分屏（裁切框 `[0, 0, 1920, 1080]`）。
- 先以 2fps 自动初抽并生成全片 0.5fps（每 2 秒一帧，共 179 帧）审计拼图，再对动画与高亮落点做精细采样核对，剔除讲者出镜镜头、过渡模糊与冗余打字中间帧，按时间严格递增归组为 29 页 / 48 张静帧，最后统一用 `pngquant --quality=80-95 --speed 1 --skip-if-larger` 压缩。全部精确时间戳记录在同目录 `manifest.json`。
- 版式特征：Anthropic 经典暖米白底色搭配赤陶红章节封面（`Evals and hill climbing` / `Automating eval design and hillclimbing with Claude`），以极简折线图、浅桃色噪声带宽、对比卡片、荧光黄局部高亮与干净的 Claude Code 桌面端微缩界面演示（Prompt diff、表格计划、单选配置弹窗）交替推进，适合参考技术机制讲解与动画分步构图。

## 收录内容（29 页 / 48 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开或连续界面步骤的页面使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m01s.png](./01_t00m01s.png) — [00:01](https://youtu.be/rjI-Xieb9v8?t=1)
- [02a_t00m05s.png](./02a_t00m05s.png) — [00:05](https://youtu.be/rjI-Xieb9v8?t=5)
- [02b_t00m08s.png](./02b_t00m08s.png) — [00:08](https://youtu.be/rjI-Xieb9v8?t=8)
- [03a_t00m10s.png](./03a_t00m10s.png) — [00:10](https://youtu.be/rjI-Xieb9v8?t=10)
- [03b_t00m12s.png](./03b_t00m12s.png) — [00:12](https://youtu.be/rjI-Xieb9v8?t=12)
- [03c_t00m12s.png](./03c_t00m12s.png) — [00:12](https://youtu.be/rjI-Xieb9v8?t=12)
- [04a_t00m22s.png](./04a_t00m22s.png) — [00:22](https://youtu.be/rjI-Xieb9v8?t=22)
- [04b_t00m26s.png](./04b_t00m26s.png) — [00:26](https://youtu.be/rjI-Xieb9v8?t=26)
- [04c_t00m31s.png](./04c_t00m31s.png) — [00:31](https://youtu.be/rjI-Xieb9v8?t=31)
- [05_t00m36s.png](./05_t00m36s.png) — [00:36](https://youtu.be/rjI-Xieb9v8?t=36)
- [06_t00m46s.png](./06_t00m46s.png) — [00:46](https://youtu.be/rjI-Xieb9v8?t=46)
- [07a_t01m02s.png](./07a_t01m02s.png) — [01:02](https://youtu.be/rjI-Xieb9v8?t=62)
- [07b_t01m07s.png](./07b_t01m07s.png) — [01:07](https://youtu.be/rjI-Xieb9v8?t=67)
- [08a_t01m20s.png](./08a_t01m20s.png) — [01:20](https://youtu.be/rjI-Xieb9v8?t=80)
- [08b_t01m24s.png](./08b_t01m24s.png) — [01:24](https://youtu.be/rjI-Xieb9v8?t=84)
- [08c_t01m31s.png](./08c_t01m31s.png) — [01:31](https://youtu.be/rjI-Xieb9v8?t=91)
- [09_t01m41s.png](./09_t01m41s.png) — [01:41](https://youtu.be/rjI-Xieb9v8?t=101)
- [10_t01m47s.png](./10_t01m47s.png) — [01:47](https://youtu.be/rjI-Xieb9v8?t=107)
- [11a_t01m54s.png](./11a_t01m54s.png) — [01:54](https://youtu.be/rjI-Xieb9v8?t=114)
- [11b_t01m56s.png](./11b_t01m56s.png) — [01:56](https://youtu.be/rjI-Xieb9v8?t=116)
- [11c_t02m02s.png](./11c_t02m02s.png) — [02:02](https://youtu.be/rjI-Xieb9v8?t=122)
- [12_t02m16s.png](./12_t02m16s.png) — [02:16](https://youtu.be/rjI-Xieb9v8?t=136)
- [13a_t02m24s.png](./13a_t02m24s.png) — [02:24](https://youtu.be/rjI-Xieb9v8?t=144)
- [13b_t02m27s.png](./13b_t02m27s.png) — [02:27](https://youtu.be/rjI-Xieb9v8?t=147)
- [14_t02m32s.png](./14_t02m32s.png) — [02:32](https://youtu.be/rjI-Xieb9v8?t=152)
- [15a_t02m45s.png](./15a_t02m45s.png) — [02:45](https://youtu.be/rjI-Xieb9v8?t=165)
- [15b_t02m51s.png](./15b_t02m51s.png) — [02:51](https://youtu.be/rjI-Xieb9v8?t=171)
- [16a_t03m02s.png](./16a_t03m02s.png) — [03:02](https://youtu.be/rjI-Xieb9v8?t=182)
- [16b_t03m10s.png](./16b_t03m10s.png) — [03:10](https://youtu.be/rjI-Xieb9v8?t=190)
- [17a_t03m18s.png](./17a_t03m18s.png) — [03:18](https://youtu.be/rjI-Xieb9v8?t=198)
- [17b_t03m22s.png](./17b_t03m22s.png) — [03:22](https://youtu.be/rjI-Xieb9v8?t=202)
- [18_t03m30s.png](./18_t03m30s.png) — [03:30](https://youtu.be/rjI-Xieb9v8?t=210)
- [19a_t03m39s.png](./19a_t03m39s.png) — [03:39](https://youtu.be/rjI-Xieb9v8?t=219)
- [19b_t03m43s.png](./19b_t03m43s.png) — [03:43](https://youtu.be/rjI-Xieb9v8?t=223)
- [20a_t03m56s.png](./20a_t03m56s.png) — [03:56](https://youtu.be/rjI-Xieb9v8?t=236)
- [20b_t04m00s.png](./20b_t04m00s.png) — [04:00](https://youtu.be/rjI-Xieb9v8?t=240)
- [21_t04m10s.png](./21_t04m10s.png) — [04:10](https://youtu.be/rjI-Xieb9v8?t=250)
- [22_t04m22s.png](./22_t04m22s.png) — [04:22](https://youtu.be/rjI-Xieb9v8?t=262)
- [23a_t04m28s.png](./23a_t04m28s.png) — [04:28](https://youtu.be/rjI-Xieb9v8?t=268)
- [23b_t04m34s.png](./23b_t04m34s.png) — [04:34](https://youtu.be/rjI-Xieb9v8?t=274)
- [24_t04m51s.png](./24_t04m51s.png) — [04:51](https://youtu.be/rjI-Xieb9v8?t=291)
- [25_t04m56s.png](./25_t04m56s.png) — [04:56](https://youtu.be/rjI-Xieb9v8?t=296)
- [26a_t05m08s.png](./26a_t05m08s.png) — [05:08](https://youtu.be/rjI-Xieb9v8?t=308)
- [26b_t05m16s.png](./26b_t05m16s.png) — [05:16](https://youtu.be/rjI-Xieb9v8?t=316)
- [26c_t05m23s.png](./26c_t05m23s.png) — [05:23](https://youtu.be/rjI-Xieb9v8?t=323)
- [27_t05m39s.png](./27_t05m39s.png) — [05:39](https://youtu.be/rjI-Xieb9v8?t=339)
- [28_t05m53s.png](./28_t05m53s.png) — [05:53](https://youtu.be/rjI-Xieb9v8?t=353)
- [29_t05m56s.png](./29_t05m56s.png) — [05:56](https://youtu.be/rjI-Xieb9v8?t=356)
