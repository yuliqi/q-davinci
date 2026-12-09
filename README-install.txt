q-davinci — 达芬奇 AI 自动剪辑

在运行 DaVinci Resolve 的 Mac 上，以运行 Paseo/Codex 的同一用户安装。
云端安装：
  npx skills add yuliqi/q-davinci -a codex -g
手动安装：从 GitHub 下载仓库 ZIP，解压后将包含 SKILL.md 和 references/ 的完整目录放入 $HOME/.agents/skills/q-davinci/。
更新已有安装：先备份旧版本到技能扫描目录以外，或使用 Skill Hub 更新源目录；不要覆盖其他技能。
检查：
  test -f "$HOME/.agents/skills/q-davinci/SKILL.md" && test -f "$HOME/.agents/skills/q-davinci/references/publishing.md" && echo OK
使用：在 Paseo 新建 Agent 会话，输入“使用 $q-davinci 制作当前项目的视频，先问答了解需求”。
如使用 Skill Hub，将完整 q-davinci 目录放入配置的源目录，再部署到对应 Agent；不要同时复制安装和软链接部署。
