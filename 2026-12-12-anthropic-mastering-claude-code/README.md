---
title: Mastering Claude Code in 30 minutes（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://www.youtube.com/live/6eBSHbLKuN0"
  - "manifest.json"
---

# Mastering Claude Code in 30 minutes

## 原始来源

- 原视频标题：Mastering Claude Code in 30 minutes
- 发布频道：Anthropic
- 原始链接：https://www.youtube.com/live/6eBSHbLKuN0
- 视频发布日期：2025-05-22
- 视频时长：28:07
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `None`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：30 分钟现场分享。原视频混合了直出 HDMI、画中画分屏、固定中景投影幕与远景机位；提取脚本跨机位去重，按画质优先（直出 > 画中画 > 中景投影幕裁切 > 远景投影幕裁切）输出纯幻灯片画面，已排除 24:00 后的 Q&A（保留 27:33 扫码尾页）。

## 收录内容（28 页 / 28 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m07s.png](./01_t00m07s.png) — [00:07](https://www.youtube.com/live/6eBSHbLKuN0?t=7)
- [02_t00m35s.png](./02_t00m35s.png) — [00:35](https://www.youtube.com/live/6eBSHbLKuN0?t=35)
- [03_t01m33s.png](./03_t01m33s.png) — [01:33](https://www.youtube.com/live/6eBSHbLKuN0?t=93)
- [04_t03m44s.png](./04_t03m44s.png) — [03:44](https://www.youtube.com/live/6eBSHbLKuN0?t=224)
- [05_t04m14s.png](./05_t04m14s.png) — [04:14](https://www.youtube.com/live/6eBSHbLKuN0?t=254)
- [06_t04m32s.png](./06_t04m32s.png) — [04:32](https://www.youtube.com/live/6eBSHbLKuN0?t=272)
- [07_t06m18s.png](./07_t06m18s.png) — [06:18](https://www.youtube.com/live/6eBSHbLKuN0?t=378)
- [08_t07m23s.png](./08_t07m23s.png) — [07:23](https://www.youtube.com/live/6eBSHbLKuN0?t=443)
- [09_t07m52s.png](./09_t07m52s.png) — [07:52](https://www.youtube.com/live/6eBSHbLKuN0?t=472)
- [10_t08m06s.png](./10_t08m06s.png) — [08:06](https://www.youtube.com/live/6eBSHbLKuN0?t=486)
- [11_t08m42s.png](./11_t08m42s.png) — [08:42](https://www.youtube.com/live/6eBSHbLKuN0?t=522)
- [12_t10m32s.png](./12_t10m32s.png) — [10:32](https://www.youtube.com/live/6eBSHbLKuN0?t=632)
- [13_t11m14s.png](./13_t11m14s.png) — [11:14](https://www.youtube.com/live/6eBSHbLKuN0?t=674)
- [14_t12m02s.png](./14_t12m02s.png) — [12:02](https://www.youtube.com/live/6eBSHbLKuN0?t=722)
- [15_t12m16s.png](./15_t12m16s.png) — [12:16](https://www.youtube.com/live/6eBSHbLKuN0?t=736)
- [16_t12m28s.png](./16_t12m28s.png) — [12:28](https://www.youtube.com/live/6eBSHbLKuN0?t=748)
- [17_t13m23s.png](./17_t13m23s.png) — [13:23](https://www.youtube.com/live/6eBSHbLKuN0?t=803)
- [18_t14m37s.png](./18_t14m37s.png) — [14:37](https://www.youtube.com/live/6eBSHbLKuN0?t=877)
- [19_t15m21s.png](./19_t15m21s.png) — [15:21](https://www.youtube.com/live/6eBSHbLKuN0?t=921)
- [20_t15m55s.png](./20_t15m55s.png) — [15:55](https://www.youtube.com/live/6eBSHbLKuN0?t=955)
- [21_t17m22s.png](./21_t17m22s.png) — [17:22](https://www.youtube.com/live/6eBSHbLKuN0?t=1042)
- [22_t17m37s.png](./22_t17m37s.png) — [17:37](https://www.youtube.com/live/6eBSHbLKuN0?t=1057)
- [23_t18m08s.png](./23_t18m08s.png) — [18:08](https://www.youtube.com/live/6eBSHbLKuN0?t=1088)
- [24_t20m43s.png](./24_t20m43s.png) — [20:43](https://www.youtube.com/live/6eBSHbLKuN0?t=1243)
- [25_t21m22s.png](./25_t21m22s.png) — [21:22](https://www.youtube.com/live/6eBSHbLKuN0?t=1282)
- [26_t22m28s.png](./26_t22m28s.png) — [22:28](https://www.youtube.com/live/6eBSHbLKuN0?t=1348)
- [27_t22m49s.png](./27_t22m49s.png) — [22:49](https://www.youtube.com/live/6eBSHbLKuN0?t=1369)
- [28_t27m33s.png](./28_t27m33s.png) — [27:33](https://www.youtube.com/live/6eBSHbLKuN0?t=1653)
