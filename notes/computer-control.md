# 操控用户 Windows 电脑的开源技能

学过，没有安装到用户电脑，也没有运行这些工具。

## 找到的项目

- vercel-labs/agent-desktop，Apache-2.0。跨平台桌面操作：读无障碍树，按 ref 点击或填写，再读一遍核对。Windows 技能说明在 skills/agent-desktop-windows/SKILL.md。
  https://github.com/vercel-labs/agent-desktop
- LukeTsengTW/windows-powershell-agent-skill。教助手写正确的 Windows PowerShell，本身不提供到用户电脑的通道。
  https://github.com/LukeTsengTW/windows-powershell-agent-skill
- Sensrey/Sensreys-windows-computer-use-pro，MIT。Windows 桌面自动化 MCP，要装到那台 Windows 上，并接到能调用它的客户端。
  https://github.com/Sensrey/Sensreys-windows-computer-use-pro

## 学到的做法（agent-desktop）

1. 先 `agent-desktop status`，确认在用户已登录的交互桌面会话里。
2. 观察：`agent-desktop snapshot -i --app "<app>"`，每个可操作元素有 ref。
3. 操作：对那次快照的 ref 点击、`set-value` 或 `type`。PowerShell 里 ref 要加引号。
4. 核对：再拍一次快照，或用 `wait`。字段里有字不等于已经保存。
5. 默认后台操作，不抢鼠标、不抢前台。只有用户明确要求才加 `--headed`。后台失败时不要自己改成前台。
6. `close-app --force` 会丢掉未保存内容，要用户同意。

## 限制

技能只是操作说明和工具。它要在目标电脑上运行。学完说明，不会自动获得操作用户电脑的能力。上次在本助手这边执行 `calc`，命令落在 Linux 环境，没有打开用户电脑上的计算器。
