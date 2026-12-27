# q-davinci

用 DaVinci Resolve 把真实素材剪成有自己风格的作品。模型根据观众、口播和画面选择切入点与节奏，也可以接手已有工程，只改你指定的部分。

## 安装或更新

### 通过对话安装

把下面这段[提示词](README-install.txt)发给能管理本机技能的助手。

```text
请按当前环境支持的方式，为当前用户全局安装或更新 q-davinci Skill。优先使用我提供的技能包，否则从 https://github.com/yuliqi/q-davinci 获取。保留本地修改，检查能否识别该技能并读取 SKILL.md 及其引用文件，告诉我安装位置和生效方式。
```

### 通过 Skills.sh 安装

准备好 Node.js 22.20 或更高版本和 `npx`，用 [Skills.sh CLI](https://skills.sh/docs/cli) 从 GitHub 仓库安装。根据使用范围选择一列，按提示选择助手。

| 操作 | 当前用户的所有项目 | 仅当前项目（在项目根目录执行） |
| --- | --- | --- |
| 安装 | `npx skills add yuliqi/q-davinci --skill q-davinci -g` | `npx skills add yuliqi/q-davinci --skill q-davinci -p` |
| 查看已安装的技能 | `npx skills list -g` | `npx skills list` |
| 只更新 q-davinci | `npx skills update q-davinci -g` | `npx skills update q-davinci -p` |

安装后，在列表中确认能看到 `q-davinci`。如需固定版本，从 [GitHub Releases](https://github.com/yuliqi/q-davinci/releases) 下载对应的 ZIP，随上方提示词一起提供。

## 使用

这是指令型 Skill。实际剪辑需要能访问素材并控制达芬奇的环境。需要 AI 时优先使用当前 Resolve MCP 可调用的原生 AI。技能包不含 Resolve、MCP 服务或编解码器。

在视频项目目录里，用自然语言说明这次想做到哪一步。

- **完整制作**　使用 q-davinci 把这组素材剪成一期视频，保留我的说话风格。选题和节奏你来定，做好成片和投稿资料。
- **局部修改**　用 q-davinci 调整 02:15 那段，讲解时让人声清楚，演示时听清设备运转，收一下开机瞬间的音量，在达芬奇里回放这段。
- **补封面**　用 q-davinci 沿用原封面的设计，补一张 3:4 竖版。
- **定稿**　用 q-davinci 导出最新成片，复用仍然有效的投稿资料。

## 交付

**审核阶段只在达芬奇里预览，不导出任何文件。** 修改后回看改动和前后衔接，定稿前通看全片。正式交付只更新需要的文件。

- [后期与验收](references/finishing.md)保留主素材的原生分辨率和帧率，直接导出一份 H.265（HEVC）视频，默认使用 MP4 封装和 AAC 音频，不另存无压缩母版。
- 按场景平衡口播、背景和设备声，重点复听启停、敲击和场景切换。正式交付前复测编码后的音轨，默认真峰值上限为 −1 dBTP。
- [封面与投稿](references/publishing.md)默认交付 4:3、16:9、3:4 三套高质量 JPG。画幅不同时按原像素裁切并重新排版。
