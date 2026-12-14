# slides-ref 协作与维护规范（AGENTS.md）

本仓库是公开的幻灯片风格参考素材库，主要作为 Git Submodule 挂载在主仓库 `cafe3310/slides-src` 的 `style-reference/` 目录下使用。向本仓库新增、修改或清理素材时，需遵守以下规范。

## 1. 仓库定位与边界

- 仅存放跨项目复用的幻灯片风格、配色、版式、图表与品牌参考素材。
- 严禁存放具体业务演讲的源码工程、未脱敏的内部文档、工单链接、内部平台代号或本机绝对路径（例如 `/Users/<name>/...`）。
- 严禁提交原始大体积演讲视频（`.mp4` / `.mov`）；视频切分参考只保留抽取后的静态截图、`manifest.json` 与说明文档（体积受控且页面必需的轻量演示短片除外，单文件不超过 5 MB）。

## 2. 目录结构与命名约定

- 每套独立参考素材在仓库根目录建立一级子目录，命名格式为 `YYYY-MM-DD-stylename`（日期为收集或整理日期，名称使用小写英文与连字符）。
- 常见子目录约定：
  - `screenshots/`：默认或深色模式 1920×1080 PNG 截图，按 `01-<slug>.png` 补零命名。
  - `screenshots-light/`：存在浅色模式时单独存放的 1920×1080 PNG 截图。
  - `html-export/`：可离线打开的单文件 HTML 及去重后的 `assets/`。
  - `web-app/`：当外部公开演讲包含复杂交互或动效时保留的相对路径静态构建产物（`base: "./"`）。
  - `manifest.json`：视频切分或结构化导出的元信息索引。
- 每个 `YYYY-MM-DD-stylename/` 子目录必须包含 `README.md`，写明：
  - 原始来源（标题、作者或频道、原始公开 URL、发布日期）
  - 创建方式（截图工具、导出参数、视频裁切与去重流程）
  - 收录内容说明（页数、图片数、版式特征）

## 3. 图片压缩与体积控制

- 向本仓库新增或更新 `.png` 截图后，提交前统一执行 `pngquant` 高保真低速档压缩：

```bash
pngquant --quality=80-95 --speed 1 --skip-if-larger --ext .png --force <file.png>
```

- 也可直接使用 `tech-talk-slide-craft` 技能内置脚本批量压缩：`node <skill_dir>/scripts/compress-style-pngs.mjs <target_dir>`。
- 提交前确认不包含 `.DS_Store` 或临时缓存文件。

## 4. 索引同步与版权合规

- 每次新增、重命名或删除参考目录后，必须同步更新根目录 [README.md](./README.md) 中的总清单、来源链接与 `previews/<name>.jpg` 拼图预览。
- 第三方参考素材必须在根目录 `README.md` 和子目录 `README.md` 中完整保留原始出处 URL 与作者/机构归属，不得删去署名或伪装为原创内容。
- 如使用 Agent 执行归档，可按需激活 `tech-talk-slide-craft` 下的子技能 `curate-style-reference`。

## 5. Submodule 协作提交流程

在主仓库 `cafe3310/slides-src` 中通过 `style-reference/` 子模块修改本仓库时，按两步提交：

1. 在 `style-reference/` 内完成素材压缩、文档同步、提交并推送至 `cafe3310/slides-ref` 的 `main` 分支。
2. 回到主仓库 `slides-src` 根目录，提交更新后的 `style-reference` 子模块指针。
