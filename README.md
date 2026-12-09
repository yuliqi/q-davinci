# q-davinci

达芬奇 AI 自动剪辑 Skill。支持多平台投稿交付，以真实素材和口播驱动创意，优先本地 DaVinci Resolve MCP / 原生 AI，支持 Paseo 多 Agent 协作。可在启动时切换平台或选择单独制作环节。

## 安装

### 方式一：通过 Paseo 对话安装（推荐）

选择运行 DaVinci Resolve 的主机，打开具有终端执行权限的 Agent 会话，直接发送：

> 帮我全局安装或更新 Skill：https://github.com/yuliqi/q-davinci

Agent 应实际执行安装或更新，并检查安装结果。主机需能够访问 GitHub 和 npm。安装后建议新建会话，以重新加载技能列表。

### 方式二：通过 Skills CLI 安装

```bash
npx skills add yuliqi/q-davinci -g
```

仅安装到 Codex：

```bash
npx skills add yuliqi/q-davinci -a codex -g -y
```

手动安装及检查方法见 [README-install.txt](README-install.txt)。

## 使用

在 Paseo 中打开视频项目目录，新建 Agent 会话，直接发送：

> 使用 $q-davinci 制作当前项目的视频。

如需先确认本期需求：

> 使用 $q-davinci，先通过问答了解本期需求，再自主完成视频制作。

也可以指定发布平台、参考资料、特殊要求，或仅执行某个制作环节。视频主题、创意、结构和时长默认根据真实口播及素材自主决定。

## 更新

在 Paseo 对话中发送：

> 帮我全局安装或更新 Skill：https://github.com/yuliqi/q-davinci

更新后建议新建会话。不需要重新部署达芬奇 MCP 或 Paseo。

## 交付规范

默认 HEVC 视频分辨率、目标平均视频码率分别取本期有效原片的最高值；不固定码率档位。通用封面、字幕、章节及多平台投稿规范见 [references/publishing.md](references/publishing.md)。软件的实际可调用能力与投稿限制由 Agent 在运行时验证。

本技能为指令型工作流，不包含 MCP 服务或编解码器。
