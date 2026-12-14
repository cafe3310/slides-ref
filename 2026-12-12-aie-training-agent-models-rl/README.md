---
title: Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/3nDMYV-QHLs"
  - "manifest.json"
---

# Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal

## 原始来源

- 原视频标题：Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal
- 发布频道：AI Engineer
- 原始链接：https://youtu.be/3nDMYV-QHLs
- 视频发布日期：2026-11-09
- 视频时长：20:51
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[416, 0, 1504, 842]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：AI Engineer 分享（Jason Mancuso, Modal）。固定分屏录制，按精确 16:9 坐标 `[416, 0, 1504, 842]` 裁去左侧会议栏、讲者画面与底部横幅，以 2fps 提取每页与多步图表动画。

## 收录内容（23 页 / 57 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m14s.png](./01_t00m14s.png) — [00:14](https://youtu.be/3nDMYV-QHLs?t=14)
- [02a_t00m22s.png](./02a_t00m22s.png) — [00:22](https://youtu.be/3nDMYV-QHLs?t=22)
- [02b_t00m36s.png](./02b_t00m36s.png) — [00:36](https://youtu.be/3nDMYV-QHLs?t=36)
- [03a_t00m54s.png](./03a_t00m54s.png) — [00:54](https://youtu.be/3nDMYV-QHLs?t=54)
- [03b_t01m11s.png](./03b_t01m11s.png) — [01:11](https://youtu.be/3nDMYV-QHLs?t=71)
- [03c_t01m16s.png](./03c_t01m16s.png) — [01:16](https://youtu.be/3nDMYV-QHLs?t=76)
- [03d_t02m04s.png](./03d_t02m04s.png) — [02:04](https://youtu.be/3nDMYV-QHLs?t=124)
- [03e_t02m38s.png](./03e_t02m38s.png) — [02:38](https://youtu.be/3nDMYV-QHLs?t=158)
- [04a_t03m36s.png](./04a_t03m36s.png) — [03:36](https://youtu.be/3nDMYV-QHLs?t=216)
- [04b_t03m46s.png](./04b_t03m46s.png) — [03:46](https://youtu.be/3nDMYV-QHLs?t=226)
- [04c_t04m07s.png](./04c_t04m07s.png) — [04:07](https://youtu.be/3nDMYV-QHLs?t=247)
- [04d_t04m27s.png](./04d_t04m27s.png) — [04:27](https://youtu.be/3nDMYV-QHLs?t=267)
- [05a_t04m46s.png](./05a_t04m46s.png) — [04:46](https://youtu.be/3nDMYV-QHLs?t=286)
- [05b_t05m24s.png](./05b_t05m24s.png) — [05:24](https://youtu.be/3nDMYV-QHLs?t=324)
- [05c_t05m35s.png](./05c_t05m35s.png) — [05:35](https://youtu.be/3nDMYV-QHLs?t=335)
- [05d_t06m06s.png](./05d_t06m06s.png) — [06:06](https://youtu.be/3nDMYV-QHLs?t=366)
- [06a_t06m10s.png](./06a_t06m10s.png) — [06:10](https://youtu.be/3nDMYV-QHLs?t=370)
- [06b_t06m32s.png](./06b_t06m32s.png) — [06:32](https://youtu.be/3nDMYV-QHLs?t=392)
- [06c_t06m44s.png](./06c_t06m44s.png) — [06:44](https://youtu.be/3nDMYV-QHLs?t=404)
- [07_t06m52s.png](./07_t06m52s.png) — [06:52](https://youtu.be/3nDMYV-QHLs?t=412)
- [08a_t07m42s.png](./08a_t07m42s.png) — [07:42](https://youtu.be/3nDMYV-QHLs?t=462)
- [08b_t08m00s.png](./08b_t08m00s.png) — [08:00](https://youtu.be/3nDMYV-QHLs?t=480)
- [09a_t08m10s.png](./09a_t08m10s.png) — [08:10](https://youtu.be/3nDMYV-QHLs?t=490)
- [09b_t08m30s.png](./09b_t08m30s.png) — [08:30](https://youtu.be/3nDMYV-QHLs?t=510)
- [10a_t08m47s.png](./10a_t08m47s.png) — [08:47](https://youtu.be/3nDMYV-QHLs?t=527)
- [10b_t09m22s.png](./10b_t09m22s.png) — [09:22](https://youtu.be/3nDMYV-QHLs?t=562)
- [11a_t09m39s.png](./11a_t09m39s.png) — [09:39](https://youtu.be/3nDMYV-QHLs?t=579)
- [11b_t09m52s.png](./11b_t09m52s.png) — [09:52](https://youtu.be/3nDMYV-QHLs?t=592)
- [11c_t10m19s.png](./11c_t10m19s.png) — [10:19](https://youtu.be/3nDMYV-QHLs?t=619)
- [11d_t11m03s.png](./11d_t11m03s.png) — [11:03](https://youtu.be/3nDMYV-QHLs?t=663)
- [12_t12m00s.png](./12_t12m00s.png) — [12:00](https://youtu.be/3nDMYV-QHLs?t=720)
- [13a_t12m33s.png](./13a_t12m33s.png) — [12:33](https://youtu.be/3nDMYV-QHLs?t=753)
- [13b_t12m54s.png](./13b_t12m54s.png) — [12:54](https://youtu.be/3nDMYV-QHLs?t=774)
- [13c_t13m05s.png](./13c_t13m05s.png) — [13:05](https://youtu.be/3nDMYV-QHLs?t=785)
- [13d_t13m12s.png](./13d_t13m12s.png) — [13:12](https://youtu.be/3nDMYV-QHLs?t=792)
- [13e_t13m17s.png](./13e_t13m17s.png) — [13:17](https://youtu.be/3nDMYV-QHLs?t=797)
- [13f_t13m18s.png](./13f_t13m18s.png) — [13:18](https://youtu.be/3nDMYV-QHLs?t=798)
- [14a_t13m27s.png](./14a_t13m27s.png) — [13:27](https://youtu.be/3nDMYV-QHLs?t=807)
- [14b_t14m07s.png](./14b_t14m07s.png) — [14:07](https://youtu.be/3nDMYV-QHLs?t=847)
- [14c_t14m22s.png](./14c_t14m22s.png) — [14:22](https://youtu.be/3nDMYV-QHLs?t=862)
- [14d_t14m40s.png](./14d_t14m40s.png) — [14:40](https://youtu.be/3nDMYV-QHLs?t=880)
- [15a_t14m54s.png](./15a_t14m54s.png) — [14:54](https://youtu.be/3nDMYV-QHLs?t=894)
- [15b_t15m01s.png](./15b_t15m01s.png) — [15:01](https://youtu.be/3nDMYV-QHLs?t=901)
- [15c_t15m17s.png](./15c_t15m17s.png) — [15:17](https://youtu.be/3nDMYV-QHLs?t=917)
- [15d_t15m38s.png](./15d_t15m38s.png) — [15:38](https://youtu.be/3nDMYV-QHLs?t=938)
- [16_t15m52s.png](./16_t15m52s.png) — [15:52](https://youtu.be/3nDMYV-QHLs?t=952)
- [17a_t16m17s.png](./17a_t16m17s.png) — [16:17](https://youtu.be/3nDMYV-QHLs?t=977)
- [17b_t16m42s.png](./17b_t16m42s.png) — [16:42](https://youtu.be/3nDMYV-QHLs?t=1002)
- [18_t17m04s.png](./18_t17m04s.png) — [17:04](https://youtu.be/3nDMYV-QHLs?t=1024)
- [19_t17m15s.png](./19_t17m15s.png) — [17:15](https://youtu.be/3nDMYV-QHLs?t=1035)
- [20_t17m56s.png](./20_t17m56s.png) — [17:56](https://youtu.be/3nDMYV-QHLs?t=1076)
- [21a_t19m18s.png](./21a_t19m18s.png) — [19:18](https://youtu.be/3nDMYV-QHLs?t=1158)
- [21b_t19m52s.png](./21b_t19m52s.png) — [19:52](https://youtu.be/3nDMYV-QHLs?t=1192)
- [21c_t19m58s.png](./21c_t19m58s.png) — [19:58](https://youtu.be/3nDMYV-QHLs?t=1198)
- [21d_t20m14s.png](./21d_t20m14s.png) — [20:14](https://youtu.be/3nDMYV-QHLs?t=1214)
- [22_t20m28s.png](./22_t20m28s.png) — [20:28](https://youtu.be/3nDMYV-QHLs?t=1228)
- [23_t20m39s.png](./23_t20m39s.png) — [20:39](https://youtu.be/3nDMYV-QHLs?t=1239)
