# 闸门与 Hooks

闸门是兜底机制：AI 忘了查记忆就去改“已有记忆的模块”时，Hook 会拦下这次修改，告诉它该调用什么。

| 档位 | 行为 |
|---|---|
| `block`（默认） | 本对话没查过该模块就一直拒绝修改，检索真正返回结果后放行 |
| `warn` | 拒绝一次并提示，之后放行 |
| `off` | 不拦截，只靠规则 |

## 拦截范围

- **写文件类工具**：Write / StrReplace / Edit / Delete 等。
- **终端写命令**：重定向、`Set-Content`、`cp`/`mv`/`Copy-Item`、`sed -i`、`perl -pi`、`git checkout/restore/apply`、`python -c`，套一层的 `powershell -Command`/`cmd /c`/`bash -c`，以及所运行脚本里写文件时的字面路径。先 `cd` 再写相对路径也能认出；here-string、heredoc 的正文当作数据，不会误拦。
- 拦截提示里直接列出该模块现行的排除项、风险和更正（最多 5 条），以及本对话还没给过的全项目级坑。

## “查过”的判定

- MCP 的 `search_memory`，或终端里运行 `pmem search --module <模块>`（要执行完且输出可见，丢弃输出不算）。
- 检索要真正返回结果才算，调用失败不算。
- 别的记忆服务也叫 `search_memory` 时，它的结果不算“查过 pmem”（pmem 的返回带 `"server": "pmem"` 标记）。

## 事后比对

脚本里拼出来的路径、格式化工具、`git stash`/`reset` 这类事前看不出写了什么的命令：

- 执行前后各比对一次未提交文件（Git、SVN 都支持），改到没查过的模块时立即提醒 AI 补查。
- 命令已经执行完，所以**只能提醒、拦不住**。
- 并行执行的多条命令各自比对；同一时段编辑工具改过的文件不算到命令头上。
- 仓库大到单次比对超过 1 秒时，暂停 24 小时。

## 记忆审查（不改代码也生效）

- 读代码、在模块里搜索时，附上该模块的现行教训摘要（每条只列一句话标题）和至多 2 条关联代码就是这个文件的功能记录，再附上本对话还没给过的全项目级坑（至多 3 条，模块还没有记忆时也附）。
- 改前拦截除了列出排除项、风险和更正，也列出关联代码就是要改的文件的功能记录，提醒不要把用户要求的行为改回去。
- 改了模块却没写记忆时，回合结束提醒每个模块写一条功能记录，另有被排除的方向、根因或坑、约束、方案取舍时再写教训；确实不用记时回复“无需记录：原因”。只改了测试、生成代码、配置（`gate.record_exempt`）的模块不提醒。
- 终端里的 `pmem search` 拿不到对话 id，Hook 在命令执行前交接，让它也参与对话内去重；上下文压缩后去重记录和已给过的全项目级坑一起清空。
- 回合结束时，本轮问题提到的、或看过代码的模块有记忆却没查过，要求 AI 查过后核对回答。
- 回合结束的追问（含“改了模块没写记忆”）以“[pmem] 以下是 pmem 自动发给 AI 的提醒”开头，用户不需要处理；Claude Code、Codex 下以 Hook 反馈的形式出现。

## Cursor 接入的 Hook 事件

sessionStart（经 `.memory/bin/pmem-hook`，没装 pmem 时提示安装）、beforeSubmitPrompt、preToolUse、afterMCPExecution、afterFileEdit、postToolUse、preCompact、stop。

Hook 出任何异常都直接放行，不会卡住开发，放行后提醒一次；错误写入本机缓存目录的 `hook-errors.log`，`pmem doctor` 会显示近 24 小时的错误。

MCP 服务由看门狗守护：崩溃、卡死或 pmem 升级后自动重启并重放握手，客户端不会断开。

## 已知限制

- 事后比对只能提醒，拦不住。
- Cursor、Claude Code、Codex 均已在真实会话验证可用；各家 Hook / MCP 细节以 `pmem init` 与 `pmem doctor` 为准。
- Cursor 不允许在提问时注入内容，纯问答的记忆审查发生在回合结束时。
- 按函数判断过期只支持 Git；SVN 按文件判断。
- 旧的 MCP 服务进程没重启时返回结果不带 pmem 标记，可改用终端 `pmem search`，或重启 Cursor。
