# 龙娘 🐉 · longniang-gpt

给 Codex 桌面端添一只白发紫眸的小白龙。龙娘会歪头等你回应，开心时还会举起小拳头为你打气。

| 挥手 | 等候 | 起跳与落地 |
| :---: | :---: | :---: |
| ![挥手](longniang-gpt/previews/waving.gif) | ![等候](longniang-gpt/previews/waiting.gif) | ![起跳与落地](longniang-gpt/previews/idle-jump-idle.gif) |

[高清立绘](longniang-gpt/portrait.png) · [完整动画](longniang-gpt/previews/all.gif) · [视频预览](longniang-gpt/previews/all.mp4)

## 导入龙娘

两种方法任选一种。请在支持自定义宠物的 Codex 桌面端操作。

> **安装时只用 [codex/longniang](longniang-gpt/codex/longniang) 里的两个文件。** 项目子目录 `longniang-gpt/`也有同名文件，属于另一套动画布局，混用可能导致画面错位。

### 方法一 · 让 Codex 帮你安装

1. 在本机 Codex 中新建对话。
2. 复制下面的文字并发送。

```text
请从下方 GitHub 仓库安装自定义宠物「龙娘」。
只下载默认分支下 longniang-gpt/codex/longniang/ 里的 pet.json 和 spritesheet.png。
检查配置指向同目录的 spritesheet.png，并确认图片尺寸为 1536 × 1872。
使用 CODEX_HOME，未设置时使用用户主目录下的 .codex。
将两个文件放入该目录下的 pets/longniang/，保留原文件名。
如果已有同名文件且内容不同，请先询问我再覆盖。
安装后请核对文件，告诉我实际安装路径，并在支持时选用龙娘。

仓库地址：https://github.com/AoHaven/longniang-gpt
```

3. 如果 Codex 无法访问仓库或写入宠物目录，可以按方法二手动安装。如果已经安装成功，直接跳到下方的「启用与确认」。

### 方法二 · 下载 ZIP 手动安装

1. 在仓库首页选择 **Code → Download ZIP**，下载后解压。
2. 打开解压后的项目文件夹，依次进入 `longniang-gpt` 和 `codex`，复制里面的整个 `longniang` 文件夹。
3. 按下表打开目标目录。如果目录还不存在，请先创建它。若你设置过 `CODEX_HOME`，请直接使用该路径下的 `pets` 文件夹。

| 系统 | 打开方式 | 默认目标目录 |
| --- | --- | --- |
| Windows | 在文件资源管理器地址栏粘贴路径，按回车 | `%USERPROFILE%\.codex\pets` |
| macOS | 在访达按 ⇧⌘G，粘贴路径后回车 | `~/.codex/pets` |
| Linux | 在文件管理器地址栏输入路径 | `~/.codex/pets` |

4. 将 `longniang` 粘贴到目标目录。若已有同名文件夹，请先备份。完成后目录结构应如下。

```text
pets/
└── longniang/
    ├── pet.json
    └── spritesheet.png
```

### 启用与确认

完全退出并重新打开 Codex，在设置中找到 **Pets（宠物）**，选择 **龙娘**。看到白发、紫眸、金色流苏的小龙并能正常播放待机动画，就安装好了。

## 常见问题

**列表里没有龙娘怎么办？**  
检查 `pets/longniang/` 的下一层是否直接包含两个文件。不要多套一层 `longniang-gpt-main` 或 `longniang`。如果整个宠物设置都找不到，请确认当前客户端支持自定义宠物。

**动画错位，或没有演示中的视线跟随？**  
本地安装包按 [OpenAI 公布的 Codex 宠物规范](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md) 使用 9 行透明精灵图，包含九组动作。项目子目录 `longniang-gpt/` 的 Pets v2 素材另有 16 个视线方向。若动画错位，请重新复制安装目录内的两个文件，再重启 Codex。

**怎么卸载？**  
先切换到其他宠物或关闭宠物显示，再将 `longniang` 文件夹移出 `pets` 目录，重启 Codex 即可。

## 动画素材与开发说明

以下参数仅适用于项目子目录 `longniang-gpt/`的 Pets v2 版本。

下载仓库并解压。使用透明动画时，请将 [精灵图](longniang-gpt/spritesheet.png)、[角色信息](longniang-gpt/pet.json) 和 [动画参数](longniang-gpt/manifest.json) 放在同一目录。预览 GIF 使用深色背景，精灵图保留透明通道。

精灵图采用 Pets v2 布局，尺寸为 1536 × 2288 像素，共 8 列、11 行。每格 192 × 208 像素，行列从 0 开始计数。每行动画从左到右播放，每帧停留时间见动画参数中的 durationsMs，单位为毫秒。

| 行 | 动作 | 帧数 | 预览 |
| ---: | --- | ---: | --- |
| 0 | 待机眨眼 | 6 | [播放](longniang-gpt/previews/idle.gif) |
| 1 | 向右跑 | 8 | [播放](longniang-gpt/previews/running-right.gif) |
| 2 | 向左跑 | 8 | [播放](longniang-gpt/previews/running-left.gif) |
| 3 | 挥手 | 4 | [播放](longniang-gpt/previews/waving.gif) |
| 4 | 跳跃 | 5 | [播放](longniang-gpt/previews/jumping.gif) |
| 5 | 失落 | 8 | [播放](longniang-gpt/previews/failed.gif) |
| 6 | 等候 | 6 | [播放](longniang-gpt/previews/waiting.gif) |
| 7 | 专注工作 | 6 | [播放](longniang-gpt/previews/running.gif) |
| 8 | 检查成果 | 6 | [播放](longniang-gpt/previews/review.gif) |

第 0 行第 6 列是独立的正面静止帧，不参与待机循环。第 9、10 行共 16 帧，从正上方起顺时针排列，每步 22.5°。其余空格保持透明。

## 制作说明

角色参考两张设定图，使用 OpenAI 图像生成工具绘制，并通过 Pets 工具完成动画组装和校验。仓库只包含成品素材、预览和配置文件。
