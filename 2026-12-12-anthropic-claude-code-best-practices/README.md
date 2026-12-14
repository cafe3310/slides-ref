---
title: Claude Code best practices | Code w/ Claude（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/gv0WHhKelSE"
  - "manifest.json"
---

# Claude Code best practices | Code w/ Claude

## 原始来源

- 原视频标题：Claude Code best practices | Code w/ Claude
- 发布频道：Anthropic
- 原始链接：https://youtu.be/gv0WHhKelSE
- 视频发布日期：2025-07-31
- 视频时长：25:53
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[0, 0, 1920, 1080]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：Code w/ Claude 主题演讲。全程提取直出 1920×1080 暖米色/暖沙色幻灯片与分步列表展开帧，过滤舞台远景、演讲者特写及 18:55 后的终端/VS Code 实操演示。

## 收录内容（15 页 / 32 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m04s.png](./01_t00m04s.png) — [00:04](https://youtu.be/gv0WHhKelSE?t=4)
- [02_t03m11s.png](./02_t03m11s.png) — [03:11](https://youtu.be/gv0WHhKelSE?t=191)
- [03_t03m15s.png](./03_t03m15s.png) — [03:15](https://youtu.be/gv0WHhKelSE?t=195)
- [04_t03m50s.png](./04_t03m50s.png) — [03:50](https://youtu.be/gv0WHhKelSE?t=230)
- [05a_t04m23s.png](./05a_t04m23s.png) — [04:23](https://youtu.be/gv0WHhKelSE?t=263)
- [05b_t04m39s.png](./05b_t04m39s.png) — [04:39](https://youtu.be/gv0WHhKelSE?t=279)
- [05c_t05m39s.png](./05c_t05m39s.png) — [05:39](https://youtu.be/gv0WHhKelSE?t=339)
- [05d_t06m01s.png](./05d_t06m01s.png) — [06:01](https://youtu.be/gv0WHhKelSE?t=361)
- [06_t06m27s.png](./06_t06m27s.png) — [06:27](https://youtu.be/gv0WHhKelSE?t=387)
- [07a_t06m34s.png](./07a_t06m34s.png) — [06:34](https://youtu.be/gv0WHhKelSE?t=394)
- [07b_t06m40s.png](./07b_t06m40s.png) — [06:40](https://youtu.be/gv0WHhKelSE?t=400)
- [07c_t07m21s.png](./07c_t07m21s.png) — [07:21](https://youtu.be/gv0WHhKelSE?t=441)
- [07d_t08m02s.png](./07d_t08m02s.png) — [08:02](https://youtu.be/gv0WHhKelSE?t=482)
- [07e_t08m55s.png](./07e_t08m55s.png) — [08:55](https://youtu.be/gv0WHhKelSE?t=535)
- [07f_t09m27s.png](./07f_t09m27s.png) — [09:27](https://youtu.be/gv0WHhKelSE?t=567)
- [07g_t10m07s.png](./07g_t10m07s.png) — [10:07](https://youtu.be/gv0WHhKelSE?t=607)
- [08_t10m34s.png](./08_t10m34s.png) — [10:34](https://youtu.be/gv0WHhKelSE?t=634)
- [09_t10m38s.png](./09_t10m38s.png) — [10:38](https://youtu.be/gv0WHhKelSE?t=638)
- [10a_t10m42s.png](./10a_t10m42s.png) — [10:42](https://youtu.be/gv0WHhKelSE?t=642)
- [10b_t12m02s.png](./10b_t12m02s.png) — [12:02](https://youtu.be/gv0WHhKelSE?t=722)
- [10c_t13m07s.png](./10c_t13m07s.png) — [13:07](https://youtu.be/gv0WHhKelSE?t=787)
- [10d_t14m07s.png](./10d_t14m07s.png) — [14:07](https://youtu.be/gv0WHhKelSE?t=847)
- [11_t15m15s.png](./11_t15m15s.png) — [15:15](https://youtu.be/gv0WHhKelSE?t=915)
- [12a_t15m20s.png](./12a_t15m20s.png) — [15:20](https://youtu.be/gv0WHhKelSE?t=920)
- [12b_t16m05s.png](./12b_t16m05s.png) — [16:05](https://youtu.be/gv0WHhKelSE?t=965)
- [12c_t16m38s.png](./12c_t16m38s.png) — [16:38](https://youtu.be/gv0WHhKelSE?t=998)
- [13_t16m56s.png](./13_t16m56s.png) — [16:56](https://youtu.be/gv0WHhKelSE?t=1016)
- [14a_t17m13s.png](./14a_t17m13s.png) — [17:13](https://youtu.be/gv0WHhKelSE?t=1033)
- [14b_t17m38s.png](./14b_t17m38s.png) — [17:38](https://youtu.be/gv0WHhKelSE?t=1058)
- [14c_t18m10s.png](./14c_t18m10s.png) — [18:10](https://youtu.be/gv0WHhKelSE?t=1090)
- [14d_t18m24s.png](./14d_t18m24s.png) — [18:24](https://youtu.be/gv0WHhKelSE?t=1104)
- [15_t25m51s.png](./15_t25m51s.png) — [25:51](https://youtu.be/gv0WHhKelSE?t=1551)
