q-davinci — 达芬奇 AI 自动剪辑

推荐：通过 Paseo 对话安装或更新
在运行 DaVinci Resolve 的主机上，打开具有终端执行权限的 Agent 会话，发送：
  帮我全局安装或更新 Skill：https://github.com/yuliqi/q-davinci
主机需能够访问 GitHub 和 npm。安装或更新完成后，建议新建 Agent 会话，以重新加载技能列表。

使用
在 Paseo 中打开视频项目目录，发送：
  使用 $q-davinci 制作当前项目的视频。
如需启动问答：
  使用 $q-davinci，先通过问答了解本期需求，再自主完成视频制作。

备用方式：Skills CLI
以运行 Paseo/Codex 的同一用户执行：
  npx skills add yuliqi/q-davinci -g
仅安装到 Codex：
  npx skills add yuliqi/q-davinci -a codex -g -y

手动安装：从 GitHub 下载仓库 ZIP，解压后将包含 SKILL.md 和 references/ 的完整目录放入 $HOME/.agents/skills/q-davinci/。
更新手动安装的版本：先备份旧版本到技能扫描目录以外，再替换对应目录；如使用 Skill Hub，则更新其源目录。不要覆盖其他技能。
检查手动安装位置：
  test -f "$HOME/.agents/skills/q-davinci/SKILL.md" && test -f "$HOME/.agents/skills/q-davinci/references/publishing.md" && echo OK
如使用 Skill Hub，将完整 q-davinci 目录放入配置的源目录，再部署到对应 Agent；不要同时复制安装和软链接部署。
