---
title: Prompting 101 | Code w/ Claude（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/ysPbXH0LpIE"
  - "manifest.json"
---

# Prompting 101 | Code w/ Claude

## 原始来源

- 原视频标题：Prompting 101 | Code w/ Claude
- 发布频道：Anthropic
- 原始链接：https://youtu.be/ysPbXH0LpIE
- 视频发布日期：2025-07-31
- 视频时长：24:52
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[0, 0, 1920, 1080]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：Code w/ Claude 主题演讲。全程提取直出 1920×1080 幻灯片（暖米色单栏、左文右深色代码双栏、渐进步骤卡片与深色致谢页），过滤 Anthropic Console 实操演示与舞台镜头。

## 收录内容（18 页 / 23 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m04s.png](./01_t00m04s.png) — [00:04](https://youtu.be/ysPbXH0LpIE?t=4)
- [02_t00m27s.png](./02_t00m27s.png) — [00:27](https://youtu.be/ysPbXH0LpIE?t=27)
- [03_t00m58s.png](./03_t00m58s.png) — [00:58](https://youtu.be/ysPbXH0LpIE?t=58)
- [04_t01m48s.png](./04_t01m48s.png) — [01:48](https://youtu.be/ysPbXH0LpIE?t=108)
- [05_t02m08s.png](./05_t02m08s.png) — [02:08](https://youtu.be/ysPbXH0LpIE?t=128)
- [06_t03m24s.png](./06_t03m24s.png) — [03:24](https://youtu.be/ysPbXH0LpIE?t=204)
- [07_t04m29s.png](./07_t04m29s.png) — [04:29](https://youtu.be/ysPbXH0LpIE?t=269)
- [08_t05m21s.png](./08_t05m21s.png) — [05:21](https://youtu.be/ysPbXH0LpIE?t=321)
- [09a_t05m42s.png](./09a_t05m42s.png) — [05:42](https://youtu.be/ysPbXH0LpIE?t=342)
- [09b_t06m04s.png](./09b_t06m04s.png) — [06:04](https://youtu.be/ysPbXH0LpIE?t=364)
- [09c_t08m48s.png](./09c_t08m48s.png) — [08:48](https://youtu.be/ysPbXH0LpIE?t=528)
- [10_t09m49s.png](./10_t09m49s.png) — [09:49](https://youtu.be/ysPbXH0LpIE?t=589)
- [11_t13m13s.png](./11_t13m13s.png) — [13:13](https://youtu.be/ysPbXH0LpIE?t=793)
- [12_t14m29s.png](./12_t14m29s.png) — [14:29](https://youtu.be/ysPbXH0LpIE?t=869)
- [13a_t15m01s.png](./13a_t15m01s.png) — [15:01](https://youtu.be/ysPbXH0LpIE?t=901)
- [13b_t16m04s.png](./13b_t16m04s.png) — [16:04](https://youtu.be/ysPbXH0LpIE?t=964)
- [14_t16m11s.png](./14_t16m11s.png) — [16:11](https://youtu.be/ysPbXH0LpIE?t=971)
- [15a_t20m13s.png](./15a_t20m13s.png) — [20:13](https://youtu.be/ysPbXH0LpIE?t=1213)
- [15b_t20m28s.png](./15b_t20m28s.png) — [20:28](https://youtu.be/ysPbXH0LpIE?t=1228)
- [15c_t22m28s.png](./15c_t22m28s.png) — [22:28](https://youtu.be/ysPbXH0LpIE?t=1348)
- [16_t22m57s.png](./16_t22m57s.png) — [22:57](https://youtu.be/ysPbXH0LpIE?t=1377)
- [17_t23m42s.png](./17_t23m42s.png) — [23:42](https://youtu.be/ysPbXH0LpIE?t=1422)
- [18_t24m50s.png](./18_t24m50s.png) — [24:50](https://youtu.be/ysPbXH0LpIE?t=1490)
