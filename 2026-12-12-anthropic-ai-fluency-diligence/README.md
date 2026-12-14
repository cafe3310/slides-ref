---
title: Lesson 10: A closer look at Diligence | AI Fluency: Framework & Foundations Course（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/QbLf2zb3oPc"
  - "manifest.json"
---

# Lesson 10: A closer look at Diligence | AI Fluency: Framework & Foundations Course

## 原始来源

- 原视频标题：Lesson 10: A closer look at Diligence | AI Fluency: Framework & Foundations Course
- 发布频道：Anthropic
- 原始链接：https://youtu.be/QbLf2zb3oPc
- 视频发布日期：2025-06-12
- 视频时长：06:51
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[0, 0, 1920, 1080]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：Anthropic AI Fluency 课程视频。保留完整 1920×1080 布局（含右侧绿卡与讲者画中画格），遮蔽讲者区域做稳定帧检测，完整提取每页高亮切换的逐条动画步骤。

## 收录内容（16 页 / 34 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m02s.png](./01_t00m02s.png) — [00:02](https://youtu.be/QbLf2zb3oPc?t=2)
- [02_t00m04s.png](./02_t00m04s.png) — [00:04](https://youtu.be/QbLf2zb3oPc?t=4)
- [03_t00m08s.png](./03_t00m08s.png) — [00:08](https://youtu.be/QbLf2zb3oPc?t=8)
- [04_t00m40s.png](./04_t00m40s.png) — [00:40](https://youtu.be/QbLf2zb3oPc?t=40)
- [05a_t00m42s.png](./05a_t00m42s.png) — [00:42](https://youtu.be/QbLf2zb3oPc?t=42)
- [05b_t00m54s.png](./05b_t00m54s.png) — [00:54](https://youtu.be/QbLf2zb3oPc?t=54)
- [05c_t01m02s.png](./05c_t01m02s.png) — [01:02](https://youtu.be/QbLf2zb3oPc?t=62)
- [05d_t01m54s.png](./05d_t01m54s.png) — [01:54](https://youtu.be/QbLf2zb3oPc?t=114)
- [06_t02m02s.png](./06_t02m02s.png) — [02:02](https://youtu.be/QbLf2zb3oPc?t=122)
- [07a_t02m04s.png](./07a_t02m04s.png) — [02:04](https://youtu.be/QbLf2zb3oPc?t=124)
- [07b_t02m06s.png](./07b_t02m06s.png) — [02:06](https://youtu.be/QbLf2zb3oPc?t=126)
- [07c_t02m08s.png](./07c_t02m08s.png) — [02:08](https://youtu.be/QbLf2zb3oPc?t=128)
- [08_t03m08s.png](./08_t03m08s.png) — [03:08](https://youtu.be/QbLf2zb3oPc?t=188)
- [09a_t03m22s.png](./09a_t03m22s.png) — [03:22](https://youtu.be/QbLf2zb3oPc?t=202)
- [09b_t03m26s.png](./09b_t03m26s.png) — [03:26](https://youtu.be/QbLf2zb3oPc?t=206)
- [09c_t03m28s.png](./09c_t03m28s.png) — [03:28](https://youtu.be/QbLf2zb3oPc?t=208)
- [10_t04m18s.png](./10_t04m18s.png) — [04:18](https://youtu.be/QbLf2zb3oPc?t=258)
- [11a_t04m31s.png](./11a_t04m31s.png) — [04:31](https://youtu.be/QbLf2zb3oPc?t=271)
- [11b_t04m33s.png](./11b_t04m33s.png) — [04:33](https://youtu.be/QbLf2zb3oPc?t=273)
- [11c_t04m34s.png](./11c_t04m34s.png) — [04:34](https://youtu.be/QbLf2zb3oPc?t=274)
- [11d_t04m36s.png](./11d_t04m36s.png) — [04:36](https://youtu.be/QbLf2zb3oPc?t=276)
- [11e_t04m38s.png](./11e_t04m38s.png) — [04:38](https://youtu.be/QbLf2zb3oPc?t=278)
- [12_t05m14s.png](./12_t05m14s.png) — [05:14](https://youtu.be/QbLf2zb3oPc?t=314)
- [13a_t05m26s.png](./13a_t05m26s.png) — [05:26](https://youtu.be/QbLf2zb3oPc?t=326)
- [13b_t05m34s.png](./13b_t05m34s.png) — [05:34](https://youtu.be/QbLf2zb3oPc?t=334)
- [13c_t05m36s.png](./13c_t05m36s.png) — [05:36](https://youtu.be/QbLf2zb3oPc?t=336)
- [13d_t05m40s.png](./13d_t05m40s.png) — [05:40](https://youtu.be/QbLf2zb3oPc?t=340)
- [13e_t05m47s.png](./13e_t05m47s.png) — [05:47](https://youtu.be/QbLf2zb3oPc?t=347)
- [14_t05m52s.png](./14_t05m52s.png) — [05:52](https://youtu.be/QbLf2zb3oPc?t=352)
- [15a_t06m03s.png](./15a_t06m03s.png) — [06:03](https://youtu.be/QbLf2zb3oPc?t=363)
- [15b_t06m10s.png](./15b_t06m10s.png) — [06:10](https://youtu.be/QbLf2zb3oPc?t=370)
- [15c_t06m32s.png](./15c_t06m32s.png) — [06:32](https://youtu.be/QbLf2zb3oPc?t=392)
- [15d_t06m38s.png](./15d_t06m38s.png) — [06:38](https://youtu.be/QbLf2zb3oPc?t=398)
- [16_t06m42s.png](./16_t06m42s.png) — [06:42](https://youtu.be/QbLf2zb3oPc?t=402)
