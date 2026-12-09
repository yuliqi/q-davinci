# q-davinci

达芬奇 AI 自动剪辑 Skill。支持多平台投稿交付，以真实素材和口播驱动创意，优先本地 DaVinci Resolve MCP / 原生 AI，支持 Paseo 多 Agent 协作。可在启动时切换平台或选择单独制作环节。

## 安装

使用 Skills CLI 安装：

```bash
npx skills add yuliqi/q-davinci -a codex -g
```

手动安装见 README-install.txt。

## 使用

在运行达芬奇的主机中打开视频项目，新建 Agent，输入：

`使用 $q-davinci 制作当前项目视频，先问答了解需求，再自主执行。`

默认 HEVC 视频分辨率、目标平均视频码率分别取本期有效原片的最高值；不固定码率档位。通用封面、字幕、章节及多平台投稿规范见 references/publishing.md。软件的实际可调用能力与投稿限制由 Agent 在运行时验证。

本技能为指令型工作流，不包含 MCP 服务或编解码器。
