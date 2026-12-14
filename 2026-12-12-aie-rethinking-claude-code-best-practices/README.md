---
title: Rethinking Claude Code Best Practices — Lydia Hallie, Anthropic（视频切分幻灯片参考）
date created: 2026-12-12 18:54
creator: cafe3310 与 Coding Agent 协作生成
background: 在对话 Technical Slide Deck Reference Materials（b7107bc7-bab0-46c9-9a56-8f90fad37924）中，通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与人工全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/vlfCjWuv4es"
  - "manifest.json"
---

# Rethinking Claude Code Best Practices — Lydia Hallie, Anthropic

## 原始来源

- 原视频标题：Rethinking Claude Code Best Practices — Lydia Hallie, Anthropic
- 发布频道：AI Engineer
- 原始链接：https://youtu.be/vlfCjWuv4es
- 视频发布日期：2026-11-12
- 视频时长：17:31
- 整理时间：2026-12-12（关联会话：Technical Slide Deck Reference Materials）

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已剥离至本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按机位坐标裁切（裁切框 `[0, 0, 1920, 1080]`），做稳定帧检测、跨机位画质优选与去重，并保留动画分步展开的关键帧。
- 完成后对全片以 0.5fps 独立全量审计并对照 YouTube 章节补齐遗漏帧，全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 本套处理说明：AI Engineer 分享（Lydia Hallie, Anthropic）。深色主题高动画交互式幻灯片，遮蔽右下角小尺寸讲者画中画后以 2fps 提取每页与动画关键帧（含流程图、并行 Agent 编排与 Sandbox 逐步展开）。

## 收录内容（31 页 / 78 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01_t00m01s.png](./01_t00m01s.png) — [00:01](https://youtu.be/vlfCjWuv4es?t=1)
- [02_t00m12s.png](./02_t00m12s.png) — [00:12](https://youtu.be/vlfCjWuv4es?t=12)
- [03a_t00m37s.png](./03a_t00m37s.png) — [00:37](https://youtu.be/vlfCjWuv4es?t=37)
- [03b_t00m54s.png](./03b_t00m54s.png) — [00:54](https://youtu.be/vlfCjWuv4es?t=54)
- [03c_t01m01s.png](./03c_t01m01s.png) — [01:01](https://youtu.be/vlfCjWuv4es?t=61)
- [04a_t01m15s.png](./04a_t01m15s.png) — [01:15](https://youtu.be/vlfCjWuv4es?t=75)
- [04b_t01m18s.png](./04b_t01m18s.png) — [01:18](https://youtu.be/vlfCjWuv4es?t=78)
- [04c_t01m20s.png](./04c_t01m20s.png) — [01:20](https://youtu.be/vlfCjWuv4es?t=80)
- [04d_t01m22s.png](./04d_t01m22s.png) — [01:22](https://youtu.be/vlfCjWuv4es?t=82)
- [04e_t01m23s.png](./04e_t01m23s.png) — [01:23](https://youtu.be/vlfCjWuv4es?t=83)
- [04f_t01m24s.png](./04f_t01m24s.png) — [01:24](https://youtu.be/vlfCjWuv4es?t=84)
- [04g_t01m26s.png](./04g_t01m26s.png) — [01:26](https://youtu.be/vlfCjWuv4es?t=86)
- [04h_t01m27s.png](./04h_t01m27s.png) — [01:27](https://youtu.be/vlfCjWuv4es?t=87)
- [05a_t01m44s.png](./05a_t01m44s.png) — [01:44](https://youtu.be/vlfCjWuv4es?t=104)
- [05b_t02m00s.png](./05b_t02m00s.png) — [02:00](https://youtu.be/vlfCjWuv4es?t=120)
- [05c_t02m14s.png](./05c_t02m14s.png) — [02:14](https://youtu.be/vlfCjWuv4es?t=134)
- [06a_t02m24s.png](./06a_t02m24s.png) — [02:24](https://youtu.be/vlfCjWuv4es?t=144)
- [06b_t02m40s.png](./06b_t02m40s.png) — [02:40](https://youtu.be/vlfCjWuv4es?t=160)
- [06c_t02m46s.png](./06c_t02m46s.png) — [02:46](https://youtu.be/vlfCjWuv4es?t=166)
- [06d_t02m56s.png](./06d_t02m56s.png) — [02:56](https://youtu.be/vlfCjWuv4es?t=176)
- [06e_t02m58s.png](./06e_t02m58s.png) — [02:58](https://youtu.be/vlfCjWuv4es?t=178)
- [06f_t03m06s.png](./06f_t03m06s.png) — [03:06](https://youtu.be/vlfCjWuv4es?t=186)
- [06g_t03m12s.png](./06g_t03m12s.png) — [03:12](https://youtu.be/vlfCjWuv4es?t=192)
- [07_t03m38s.png](./07_t03m38s.png) — [03:38](https://youtu.be/vlfCjWuv4es?t=218)
- [08a_t03m56s.png](./08a_t03m56s.png) — [03:56](https://youtu.be/vlfCjWuv4es?t=236)
- [08b_t04m12s.png](./08b_t04m12s.png) — [04:12](https://youtu.be/vlfCjWuv4es?t=252)
- [08c_t04m30s.png](./08c_t04m30s.png) — [04:30](https://youtu.be/vlfCjWuv4es?t=270)
- [09_t04m49s.png](./09_t04m49s.png) — [04:49](https://youtu.be/vlfCjWuv4es?t=289)
- [10_t05m14s.png](./10_t05m14s.png) — [05:14](https://youtu.be/vlfCjWuv4es?t=314)
- [11_t05m27s.png](./11_t05m27s.png) — [05:27](https://youtu.be/vlfCjWuv4es?t=327)
- [12_t05m35s.png](./12_t05m35s.png) — [05:35](https://youtu.be/vlfCjWuv4es?t=335)
- [13_t05m47s.png](./13_t05m47s.png) — [05:47](https://youtu.be/vlfCjWuv4es?t=347)
- [14_t06m02s.png](./14_t06m02s.png) — [06:02](https://youtu.be/vlfCjWuv4es?t=362)
- [15_t06m05s.png](./15_t06m05s.png) — [06:05](https://youtu.be/vlfCjWuv4es?t=365)
- [16_t06m33s.png](./16_t06m33s.png) — [06:33](https://youtu.be/vlfCjWuv4es?t=393)
- [17a_t06m58s.png](./17a_t06m58s.png) — [06:58](https://youtu.be/vlfCjWuv4es?t=418)
- [17b_t07m06s.png](./17b_t07m06s.png) — [07:06](https://youtu.be/vlfCjWuv4es?t=426)
- [17c_t07m14s.png](./17c_t07m14s.png) — [07:14](https://youtu.be/vlfCjWuv4es?t=434)
- [17d_t07m26s.png](./17d_t07m26s.png) — [07:26](https://youtu.be/vlfCjWuv4es?t=446)
- [17e_t08m19s.png](./17e_t08m19s.png) — [08:19](https://youtu.be/vlfCjWuv4es?t=499)
- [17f_t08m40s.png](./17f_t08m40s.png) — [08:40](https://youtu.be/vlfCjWuv4es?t=520)
- [18_t09m10s.png](./18_t09m10s.png) — [09:10](https://youtu.be/vlfCjWuv4es?t=550)
- [19_t09m30s.png](./19_t09m30s.png) — [09:30](https://youtu.be/vlfCjWuv4es?t=570)
- [20a_t09m44s.png](./20a_t09m44s.png) — [09:44](https://youtu.be/vlfCjWuv4es?t=584)
- [20b_t09m52s.png](./20b_t09m52s.png) — [09:52](https://youtu.be/vlfCjWuv4es?t=592)
- [21_t10m16s.png](./21_t10m16s.png) — [10:16](https://youtu.be/vlfCjWuv4es?t=616)
- [22_t10m26s.png](./22_t10m26s.png) — [10:26](https://youtu.be/vlfCjWuv4es?t=626)
- [23a_t10m48s.png](./23a_t10m48s.png) — [10:48](https://youtu.be/vlfCjWuv4es?t=648)
- [23b_t11m13s.png](./23b_t11m13s.png) — [11:13](https://youtu.be/vlfCjWuv4es?t=673)
- [23c_t11m37s.png](./23c_t11m37s.png) — [11:37](https://youtu.be/vlfCjWuv4es?t=697)
- [23d_t12m00s.png](./23d_t12m00s.png) — [12:00](https://youtu.be/vlfCjWuv4es?t=720)
- [24a_t12m07s.png](./24a_t12m07s.png) — [12:07](https://youtu.be/vlfCjWuv4es?t=727)
- [24b_t12m25s.png](./24b_t12m25s.png) — [12:25](https://youtu.be/vlfCjWuv4es?t=745)
- [24c_t12m57s.png](./24c_t12m57s.png) — [12:57](https://youtu.be/vlfCjWuv4es?t=777)
- [24d_t13m04s.png](./24d_t13m04s.png) — [13:04](https://youtu.be/vlfCjWuv4es?t=784)
- [25_t13m23s.png](./25_t13m23s.png) — [13:23](https://youtu.be/vlfCjWuv4es?t=803)
- [26a_t13m28s.png](./26a_t13m28s.png) — [13:28](https://youtu.be/vlfCjWuv4es?t=808)
- [26b_t13m32s.png](./26b_t13m32s.png) — [13:32](https://youtu.be/vlfCjWuv4es?t=812)
- [26c_t13m39s.png](./26c_t13m39s.png) — [13:39](https://youtu.be/vlfCjWuv4es?t=819)
- [26d_t13m40s.png](./26d_t13m40s.png) — [13:40](https://youtu.be/vlfCjWuv4es?t=820)
- [26e_t13m42s.png](./26e_t13m42s.png) — [13:42](https://youtu.be/vlfCjWuv4es?t=822)
- [26f_t13m44s.png](./26f_t13m44s.png) — [13:44](https://youtu.be/vlfCjWuv4es?t=824)
- [26g_t13m46s.png](./26g_t13m46s.png) — [13:46](https://youtu.be/vlfCjWuv4es?t=826)
- [26h_t13m48s.png](./26h_t13m48s.png) — [13:48](https://youtu.be/vlfCjWuv4es?t=828)
- [26i_t13m51s.png](./26i_t13m51s.png) — [13:51](https://youtu.be/vlfCjWuv4es?t=831)
- [26j_t13m52s.png](./26j_t13m52s.png) — [13:52](https://youtu.be/vlfCjWuv4es?t=832)
- [26k_t13m54s.png](./26k_t13m54s.png) — [13:54](https://youtu.be/vlfCjWuv4es?t=834)
- [26l_t13m58s.png](./26l_t13m58s.png) — [13:58](https://youtu.be/vlfCjWuv4es?t=838)
- [26m_t14m27s.png](./26m_t14m27s.png) — [14:27](https://youtu.be/vlfCjWuv4es?t=867)
- [27_t14m40s.png](./27_t14m40s.png) — [14:40](https://youtu.be/vlfCjWuv4es?t=880)
- [28_t14m54s.png](./28_t14m54s.png) — [14:54](https://youtu.be/vlfCjWuv4es?t=894)
- [29a_t15m10s.png](./29a_t15m10s.png) — [15:10](https://youtu.be/vlfCjWuv4es?t=910)
- [29b_t15m56s.png](./29b_t15m56s.png) — [15:56](https://youtu.be/vlfCjWuv4es?t=956)
- [29c_t15m58s.png](./29c_t15m58s.png) — [15:58](https://youtu.be/vlfCjWuv4es?t=958)
- [29d_t16m00s.png](./29d_t16m00s.png) — [16:00](https://youtu.be/vlfCjWuv4es?t=960)
- [30a_t16m35s.png](./30a_t16m35s.png) — [16:35](https://youtu.be/vlfCjWuv4es?t=995)
- [30b_t17m03s.png](./30b_t17m03s.png) — [17:03](https://youtu.be/vlfCjWuv4es?t=1023)
- [31_t17m26s.png](./31_t17m26s.png) — [17:26](https://youtu.be/vlfCjWuv4es?t=1046)
