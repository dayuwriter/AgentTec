# AgentTec

AI Agent 研发与前沿技术调研文档仓库。

## 调研报告

- [2026 年主流与前沿 AI Agent 架构深度调研报告](docs/agent-architectures-survey.md)：涵盖架构演进光谱、底层共性支柱（Context Engineering / Harness Engineering / MCP & A2A）、八大主流与前沿架构分章深度剖析（附 Mermaid 架构图与行业实证数据）及生产级组合范式与选型指南。
- [Multica 架构解析：Agent Runtime、远端调用与多机协作机制](docs/multica-architecture-analysis.md)：解析 Multica 的控制面与执行面分离架构、Daemon 反向 WebSocket 长连接与本地 CLI 子进程调度机制、DeepSeek Harness CLI 接入配置、多机 Runtime 切换与解耦模型，以及协作组织级 Agent 与传统执行循环（Agent Loop）的核心差异。
- [构建优秀的 AI Agent 测试集合：理论基础、工程方法论与最佳实践指南](docs/agent-eval-suite-guide.md)：系统阐述 AI Agent 评测的五大总体方针（多步轨迹与终态联合评测、Capability/Regression 双轨与晋升、Trace-to-Eval 飞轮、三层评测与强隔离）、核心理论依据（`pass@k` vs `pass^k`、过程与结果评估、ABC 效度规范、污染/饱和与 LLM Judge 偏差的 Rogan-Gladen 统计校准）、工程构建方法论（Taxonomy、Golden/合成配比、三层 Grader、沙箱/Record-Replay 与三级 CI/CD 成本控制）、2025–2026 代表性基准与企业案例剖析（Anthropic/OpenAI、τ-bench/τ²-bench、SWE-bench 谱系/OSWorld/WebArena/GAIA、Hebbia/LangSmith/Parlance Labs）及 0→1 落地检查清单。

