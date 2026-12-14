---
title: All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI（视频切分幻灯片参考）
date created: 2026-12-14 15:20
creator: cafe3310 与 Coding Agent 协作生成
background: 通过 yt-dlp 下载原始 1080p 技术演讲视频并用脚本自动裁切、去重与 0.5fps 全量审计补齐的完整幻灯片参考集。
references:
  - "https://youtu.be/O_zcc6Xl12g"
  - "manifest.json"
---

# All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI

## 原始来源

- 原视频标题：All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI
- 发布频道：AI Engineer
- 原始链接：https://youtu.be/O_zcc6Xl12g
- 视频发布日期：2026-11-14
- 视频时长：17:31
- 整理时间：2026-12-14

## 创建方式

- 使用 `yt-dlp` 下载原始 1080p 视频与 `.info.json` 元数据（原始 `.mp4` 已留在本地 `stripped-assets/videos/`，不进入 Git 追踪）。
- 使用 Python 与 `ffmpeg` 按精确 16:9 无黑边机位坐标裁切（裁切框 `[434, 16, 1470, 826]`），以 2fps 做稳定帧检测、去重与动画分步归组。
- 完成后对全片以 0.5fps 做独立全量漏帧审计，补齐 4 处低平坦度插画/实景配图及结尾呼应页，剔除过渡残影并精简录屏演示冗余帧，再统一用 `pngquant --quality=80-95 --speed 1 --skip-if-larger` 压缩。全部精确时间戳与裁切参数记录在同目录 `manifest.json`。
- 版式特征：白底极简手绘风格（Excalidraw 架构图、手绘角色插画、低噪柱状图与简洁大字过渡页），适合参考技术分享的节奏控制、金字塔/循环图示和对比插画表达。

## 收录内容（39 页 / 52 张 PNG + manifest.json）

- 文件命名规则：单帧静态页为 `<页码>_t<分>m<秒>s.png`，含动画分步展开页使用 `a/b/c...` 后缀区分阶段。

## 时间戳索引

- [01a_t00m22s.png](./01a_t00m22s.png) — [00:22](https://youtu.be/O_zcc6Xl12g?t=22)
- [01b_t00m34s.png](./01b_t00m34s.png) — [00:34](https://youtu.be/O_zcc6Xl12g?t=34)
- [02_t00m36s.png](./02_t00m36s.png) — [00:36](https://youtu.be/O_zcc6Xl12g?t=36)
- [03_t00m43s.png](./03_t00m43s.png) — [00:43](https://youtu.be/O_zcc6Xl12g?t=43)
- [04_t00m55s.png](./04_t00m55s.png) — [00:55](https://youtu.be/O_zcc6Xl12g?t=55)
- [05_t01m24s.png](./05_t01m24s.png) — [01:24](https://youtu.be/O_zcc6Xl12g?t=84)
- [06a_t01m33s.png](./06a_t01m33s.png) — [01:33](https://youtu.be/O_zcc6Xl12g?t=93)
- [06b_t01m44s.png](./06b_t01m44s.png) — [01:44](https://youtu.be/O_zcc6Xl12g?t=104)
- [07a_t02m03s.png](./07a_t02m03s.png) — [02:03](https://youtu.be/O_zcc6Xl12g?t=123)
- [07b_t02m10s.png](./07b_t02m10s.png) — [02:10](https://youtu.be/O_zcc6Xl12g?t=130)
- [07c_t02m33s.png](./07c_t02m33s.png) — [02:33](https://youtu.be/O_zcc6Xl12g?t=153)
- [07d_t02m49s.png](./07d_t02m49s.png) — [02:49](https://youtu.be/O_zcc6Xl12g?t=169)
- [08_t03m00s.png](./08_t03m00s.png) — [03:00](https://youtu.be/O_zcc6Xl12g?t=180)
- [09a_t03m28s.png](./09a_t03m28s.png) — [03:28](https://youtu.be/O_zcc6Xl12g?t=208)
- [09b_t04m02s.png](./09b_t04m02s.png) — [04:02](https://youtu.be/O_zcc6Xl12g?t=242)
- [10_t04m25s.png](./10_t04m25s.png) — [04:25](https://youtu.be/O_zcc6Xl12g?t=265)
- [11_t04m52s.png](./11_t04m52s.png) — [04:52](https://youtu.be/O_zcc6Xl12g?t=292)
- [12_t04m58s.png](./12_t04m58s.png) — [04:58](https://youtu.be/O_zcc6Xl12g?t=298)
- [13_t05m26s.png](./13_t05m26s.png) — [05:26](https://youtu.be/O_zcc6Xl12g?t=326)
- [14a_t06m10s.png](./14a_t06m10s.png) — [06:10](https://youtu.be/O_zcc6Xl12g?t=370)
- [14b_t06m28s.png](./14b_t06m28s.png) — [06:28](https://youtu.be/O_zcc6Xl12g?t=388)
- [15_t06m56s.png](./15_t06m56s.png) — [06:56](https://youtu.be/O_zcc6Xl12g?t=416)
- [16_t07m23s.png](./16_t07m23s.png) — [07:23](https://youtu.be/O_zcc6Xl12g?t=443)
- [17_t08m20s.png](./17_t08m20s.png) — [08:20](https://youtu.be/O_zcc6Xl12g?t=500)
- [18_t09m10s.png](./18_t09m10s.png) — [09:10](https://youtu.be/O_zcc6Xl12g?t=550)
- [19_t09m40s.png](./19_t09m40s.png) — [09:40](https://youtu.be/O_zcc6Xl12g?t=580)
- [20a_t10m02s.png](./20a_t10m02s.png) — [10:02](https://youtu.be/O_zcc6Xl12g?t=602)
- [20b_t10m36s.png](./20b_t10m36s.png) — [10:36](https://youtu.be/O_zcc6Xl12g?t=636)
- [20c_t10m38s.png](./20c_t10m38s.png) — [10:38](https://youtu.be/O_zcc6Xl12g?t=638)
- [21_t10m50s.png](./21_t10m50s.png) — [10:50](https://youtu.be/O_zcc6Xl12g?t=650)
- [22a_t11m36s.png](./22a_t11m36s.png) — [11:36](https://youtu.be/O_zcc6Xl12g?t=696)
- [22b_t11m40s.png](./22b_t11m40s.png) — [11:40](https://youtu.be/O_zcc6Xl12g?t=700)
- [22c_t11m46s.png](./22c_t11m46s.png) — [11:46](https://youtu.be/O_zcc6Xl12g?t=706)
- [22d_t11m50s.png](./22d_t11m50s.png) — [11:50](https://youtu.be/O_zcc6Xl12g?t=710)
- [23_t11m52s.png](./23_t11m52s.png) — [11:52](https://youtu.be/O_zcc6Xl12g?t=712)
- [24_t12m06s.png](./24_t12m06s.png) — [12:06](https://youtu.be/O_zcc6Xl12g?t=726)
- [25_t12m22s.png](./25_t12m22s.png) — [12:22](https://youtu.be/O_zcc6Xl12g?t=742)
- [26_t12m32s.png](./26_t12m32s.png) — [12:32](https://youtu.be/O_zcc6Xl12g?t=752)
- [27_t12m55s.png](./27_t12m55s.png) — [12:55](https://youtu.be/O_zcc6Xl12g?t=775)
- [28_t13m20s.png](./28_t13m20s.png) — [13:20](https://youtu.be/O_zcc6Xl12g?t=800)
- [29_t13m32s.png](./29_t13m32s.png) — [13:32](https://youtu.be/O_zcc6Xl12g?t=812)
- [30_t13m46s.png](./30_t13m46s.png) — [13:46](https://youtu.be/O_zcc6Xl12g?t=826)
- [31_t13m54s.png](./31_t13m54s.png) — [13:54](https://youtu.be/O_zcc6Xl12g?t=834)
- [32_t14m15s.png](./32_t14m15s.png) — [14:15](https://youtu.be/O_zcc6Xl12g?t=855)
- [33_t14m30s.png](./33_t14m30s.png) — [14:30](https://youtu.be/O_zcc6Xl12g?t=870)
- [34_t14m37s.png](./34_t14m37s.png) — [14:37](https://youtu.be/O_zcc6Xl12g?t=877)
- [35_t15m33s.png](./35_t15m33s.png) — [15:33](https://youtu.be/O_zcc6Xl12g?t=933)
- [36a_t15m50s.png](./36a_t15m50s.png) — [15:50](https://youtu.be/O_zcc6Xl12g?t=950)
- [36b_t16m02s.png](./36b_t16m02s.png) — [16:02](https://youtu.be/O_zcc6Xl12g?t=962)
- [37_t16m08s.png](./37_t16m08s.png) — [16:08](https://youtu.be/O_zcc6Xl12g?t=968)
- [38_t16m20s.png](./38_t16m20s.png) — [16:20](https://youtu.be/O_zcc6Xl12g?t=980)
- [39_t16m56s.png](./39_t16m56s.png) — [16:56](https://youtu.be/O_zcc6Xl12g?t=1016)
