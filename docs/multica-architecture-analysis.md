# Multica 架构解析：Agent Runtime、远端调用与多机协作机制

## 1. 什么是 Agent Runtime，Multica 是如何调用远端 Agent 的？

**Agent Runtime** 指的是承载、隔离并实际驱动 AI Agent 执行任务的运行环境与调度层；而在 **Multica** 里，它并不是传统意义上云端托管的容器引擎，而是**目标机器上跑的 Daemon（守护进程）+ 本机检测到的 AI 编程工具**。Multica 之所以能调用「远端 Agent」，本质上是把**控制面（任务编排、看板、状态）**放在 Server，把**执行面（Daemon）**放在远端可信设备上，再通过**出站长连接拉取/唤醒任务**，而不是让 Server 直接 SSH 或入站打进内网。

### 什么是 Agent Runtime
* **职责定位**：把抽象的「任务/指令」变成可落地的执行过程，包括环境准备、上下文注入、进程拉起、权限与超时控制、状态回传。
* **在 Multica 中的形态**：装好 CLI/桌面端并启动 `multica daemon` 后，Daemon 会扫描 `PATH` 识别可用的 AI 编程工具（如 Claude Code、Codex、DeepSeek Harness 等），并在控制台注册为一个 Runtime。
* **安全边界**：API Key、登录态和仓库访问留在执行机本地，Server 不直接接触凭证与工具进程。

### Multica 调用远端 Agent 的机制
1. **反向连接，绕开内网穿透难题**
   远端机器上的 Daemon 主动连向 Multica Server，维持 **WebSocket 长连接**（辅以心跳与离线判定），Server 通过推送唤醒（wakeup）或下发变更，Daemon 回报进度。这样即使远端设备在 NAT/防火墙后，也不需要暴露入站端口。
2. **任务认领与执行记录**
   在看板分配 Issue 或 `@` 提及 Agent 后，Server 生成对应的运行记录；远端 Runtime 领取任务后才开始干活。
3. **隔离工作区与分层注入上下文**
   每个 Task 会创建独立工作目录，按层注入指令文件（如 `CLAUDE.md` / `AGENTS.md`）、Skill 文档、仓库/Issue 上下文与 Git 分支/worktree 配置，再 shell out 拉起本地 CLI 执行。
4. **结果回写与协作闭环**
   执行中的日志、评论、状态流转通过连接写回 Server，方便多 Agent 接力或人工审阅。

### 使用时的关键取舍
* **信任前提**：任务执行倾向于免交互/高权限模式以防卡死，因此「远端 Agent」更适合跑在**可控的可信设备**（如独立开发机、跳板机、受控 CI 节点）上，而不是随便连陌生机器。
* **排错重点**：常见卡点多在远端环境——`PATH` 没刷新导致扫不到 CLI、Daemon 启动后未重启、登录态过期，或网络波动导致 Runtime 掉线。

---

## 2. 底层是通过 CLI 命令启动的吗？

**是的，底层执行确实是通过 CLI 命令（子进程）启动的，但触发它的是远端机器上常驻的 Daemon（守护进程），而不是 Server 直接在网络上发 CLI 指令。**

### 第一步：网络触发层（Server 不连远端，而是远端主动来找 Server）
Multica 的服务端（控制面）**不会**通过 SSH 或开放端口去主动连接远端机器，而是靠远端机器上提前跑起来的 **`multica daemon`**：
* **长连接与心跳**：远端机器上的 `multica daemon` 启动后，会主动向 Multica Server 发起并维持一个 **WebSocket 连接**（同时定期发 HTTP 心跳报活，大约 90 秒没心跳会被判定离线）。
* **下发唤醒**：当在网页看板上把任务指派给某个远端 Agent 时，Server 会把任务写进队列，并通过这条现有的 WebSocket 连接向对应的远端 Daemon 发送「唤醒（Wakeup）」信号。
* **认领任务**：远端 Daemon 收到信号后，再通过 HTTP API 向 Server 正式认领（Claim）这个任务并拉取详情。

### 第二步：本地执行层（Daemon 用子进程调起本地 CLI）
远端 Daemon 拿到任务详情后，接下来的动作完全发生在远端机器本地：
1. **准备独立目录与上下文**：Daemon 会为这个任务创建一个隔离的工作目录（配置好 Git 仓库或 worktree），并自动把任务说明、项目规范文件（如 `CLAUDE.md` / `AGENTS.md`）和所需的 Skill 写入该目录。
2. **Shell Out 启动 CLI 子进程**：Daemon 在这个准备好的目录里，直接以**子进程（Child Process / Shell Out）**的方式执行本地装好的 AI 编程工具的 CLI 命令（例如非交互模式下的 `claude -p ...` 或 `codex ...`）。
3. **捕获输出并回传**：CLI 跑起来后，读取目录里的上下文调用大模型干活；Daemon 则实时监听这个子进程的标准输出（stdout/stderr）和退出状态，把进度日志、结果状态持续回传给 Multica Server。

> **一句话总结**：远端能被调用，是因为远端机器先跑了一个 **Daemon 卧底**连着服务器；服务器喊一声，这个卧底就在远端本地**建好文件夹、塞好提示词，然后像在终端里敲命令一样，开个子进程把本地的 CLI 工具拉起来跑**。

---

## 3. 只装了 DeepSeek Harness 桌面端（IDE），没有装 DSH CLI，能检测到吗？

**不能。如果只装了桌面版（GUI/IDE）而没有把 `dsh` 命令注册到系统 `PATH`（即没有安装 CLI），Multica Daemon 就检测不到它。**

### 为什么检测不到？
1. **Multica Daemon 只认可执行命令**：Multica 探测本机 Runtime 的机制是通过 `LookPath` 去系统环境变量 `PATH` 里查找对应的命令行二进制文件（对于 DeepSeek Harness，它找的就是 `dsh`）。它不会去扫描桌面软件列表或启动图形界面应用。
2. **需要支持无头/标准输入输出模式**：Multica 实际调度 DeepSeek Harness 时，是在后台以子进程拉起 `dsh --profile multica --stdio` 来通信的。

### 怎么让 Multica 检测到？
**不需要**重新用 npm/pnpm 单独安装一套 CLI，直接从已装好的 DeepSeek Harness 桌面端里导出命令即可：
1. **在桌面端一键注册 CLI**：打开 DeepSeek Harness 桌面端，在顶部菜单找到 **Manage dsh Command…**，点击 **Install**。它会自动把桌面端内置的 `dsh` 软链接/注册到系统 `PATH` 中（CLI 版本也会随桌面端自动同步更新）。
2. **安装 Multica 专用 Profile**：`dsh` 接入 Multica 还需要对应的 `multica` runtime profile（支持 `dsh --profile multica --stdio`）。
3. **验证与重启 Daemon**：
   * 新开一个终端，输入 `dsh --version` 确认能正常输出版本号。
   * 执行 `multica daemon restart` 让 Multica 重新扫描 `PATH`，即可在控制台看到 DeepSeek Harness 作为可用 Runtime 出现。

---

## 4. 多台电脑（A、B、C）都可以作为主 Agent 并支持切换吗？

**可以，A、B、C 三台电脑都可以同时接入同一个 Workspace 作为执行节点，并且支持随时切换；但需要注意 Multica 里的核心概念是「Agent（角色）」和「Runtime（机器节点）」分离的，切换通常需要手动在后台改绑定，或者直接给三台电脑分别建一个 Agent。**

### 核心机制：Agent 是「工位」，A/B/C 是「打工人」
每台电脑运行 `multica daemon` 后，都会注册为独立的 **Runtime（运行时节点）**，默认按机器名区分（如 `Claude (PC-A)`、`Claude (PC-B)`、`Claude (PC-C)`）：
* **三台机器可以同时在线**：只要 A、B、C 都登录了同一个账号并连接到同一个 Workspace，控制台的 Runtimes 列表里就会同时出现这三台设备。
* **A/B/C 都可以承接主 Agent**：在创建或编辑「主 Agent」时，可以自由指定它底层到底由 A、B 还是 C 上的 Runtime 来执行。

### 两种切换方式
* **方式一：修改主 Agent 绑定的 Runtime（手动切换主节点）**
  * **做法**：平时主 Agent 绑定在电脑 A 上；当 A 关机或切换办公地点时，打开该 Agent 的设置页面，把 Runtime 下拉框从 `PC-A` 改成 `PC-B` 或 `PC-C`。
  * **特点**：所有历史对话、Agent 人设、Skill 都保留在同一个主 Agent 名下；缺点是 A 离线时不会自动故障转移到 B，需要手动切换。
* **方式二：给 A、B、C 分别建一个独立 Agent（派单时切换）**
  * **做法**：在 Workspace 里建三个 Agent（例如 `主开发-A`、`主力机-B`、`云端备用-C`），各自绑定对应的电脑 Runtime。
  * **特点**：提 Issue 或 `@` 呼叫时直接指派给对应的 Agent，甚至可以让三台电脑**同时并行**处理三个不同的子任务，不需要反复改配置。

### 多台电脑切换的注意事项
* **本地环境与仓库同步**：Multica 同步的是任务状态和指令，代码仓库在各台电脑本地。切换电脑后，目标电脑必须提前配置好对应的 Git 仓库权限、本地环境（如 `dsh` 登录态、API Key）。
* **注意命名区分**：如果三台电脑系统主机名撞车，启动 Daemon 时建议加上 `--device-name` 参数（如 `multica daemon start --device-name PC-A`），防止在后台列表里混淆。

---

## 5. Runtime 和 Agent 的核心区别

在 Multica 中，**Agent** 是「虚拟员工/岗位」，**Runtime** 才是「电脑和工具」。

| 维度             | Agent（数字员工 / 角色）                                     | Runtime（运行时 / 算力节点）                                |
| :--------------- | :----------------------------------------------------------- | :---------------------------------------------------------- |
| **本质是什么**   | **逻辑概念**，存在 Multica 云端                              | **物理实例**，跑在本地电脑上（`daemon` + `dsh`/Claude CLI） |
| **包含什么内容** | 名字、头像、提示词人设、绑定的 **Skills**、任务历史、看板上的身份 | 具体的电脑设备、本地环境变量、API Key、本机 Git 仓库权限    |
| **生命周期**     | 长期存在，不会因为关机而消失                                 | 电脑开机跑 Daemon 就在线，关机或断网就离线                  |
| **如何交互**     | 在看板上指派 Issue 或 `@` 呼叫的对象                         | 在后台设置里分配给 Agent 的「干活机器」                     |

### 生活类比
* **Agent** = 公司里的正式职位（如**「主开发工程师」**），有工牌、工作手册（Skills）和交接记录。
* **Runtime** = 不同的工位或电脑设备（电脑 A、B、C）。
* 换电脑时，只需在系统里把「主开发工程师」的工位改绑到另一台电脑，他依然带着全套 Skills 和历史记录，无需重新配置人设或分散任务记录。

---

## 6. Multica 的 Agent 与传统「执行 Loop」Agent 的区别

传统的单机 Agent 指的是**单次任务的执行循环（Agent Loop）**（接收目标 → 思考规划 → 调用工具读写文件/跑终端 → 观察结果 → 循环直到完成）。Multica 将这个底层 Loop 下放给了本地 CLI 工具（如 `dsh`、Claude Code），自己往上抽象了一层**组织协作级 Agent**。

| 维度           | 传统 Agent（执行引擎级）                               | Multica 里的 Agent（协作组织级）                             |
| :------------- | :----------------------------------------------------- | :----------------------------------------------------------- |
| **核心本质**   | **单次任务的执行循环（Agent Loop）**                   | **长期存在的项目成员 / 岗位身份**                            |
| **驱动机制**   | 靠 Prompt + Function Calling / Tool Use 不断循环调工具 | 靠**事件驱动**（看板派单、Issue 状态流转、被 `@` 提及）      |
| **干活的是谁** | 自己直接读写文件、执行 Shell 命令                      | 不直接动手，而是把任务打包派发给绑定的 **Runtime** 去跑 Loop |
| **记忆与沉淀** | 局限于单次会话上下文（Session）或本地文件              | 跨任务、跨机器沉淀在团队协作历史、Issue 评论和云端 Skills 里 |
| **类比对象**   | 正在终端里敲代码、跑单测的**大脑+双手**                | 飞书/Jira 里的**员工账号、头像、工牌和岗位职责**             |

### Multica 这样抽象的价值
1. **解耦「身份」与「算力」**：干活的 Loop 依赖具体电脑的本地环境；拆出 Runtime 后，上层的 Agent 身份可以脱离单台电脑存在，随时在多台机器之间切换算力。
2. **统一任务入口**：无需分别登录多台电脑盯终端，在同一个任务看板上派单，底层 Loop 跑完后自动回写结果。
3. **支持多 Loop 接力**：例如「架构师 Agent」（绑定电脑 A 的 Claude Code）拆解需求写文档后，自动流转给「开发 Agent」（绑定电脑 B 的 DeepSeek Harness）执行编码 Loop，实现跨工具、跨设备协作。