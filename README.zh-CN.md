<p align="center"><b>简体中文</b> &nbsp; / &nbsp; <a href="https://github.com/dmety">English ↗</a></p>

<p align="center">
  <img src="./assets/header.svg" width="100%" alt="dmety — AI, interfaces and creative experiments" />
</p>

<p align="center">
  <b>让 AI Agent 走进真实业务。</b><br />
  关注 Agent 应用、Java 后端工程与可靠性验证。
</p>

<p align="center">
  <a href="https://github.com/dmety?tab=repositories">探索项目 ↗</a> &nbsp;·&nbsp;
  <a href="https://github.com/dmety/Personal-knowledge-base">知序 · 个人知识库 ↗</a> &nbsp;·&nbsp;
  <a href="https://github.com/dmety/Travel-Assistant-Agent">出逃计划 · 旅游助手 ↗</a>
</p>

---

### / IDENTITY · 我在构建什么

Hi, I'm **dmety**. 我关注 **AI Agent 应用 × Java 后端工程 × 可靠性验证**，从实际业务场景出发，重视可验证的工具调用、状态约束和回归测试。

| 方向 | 我在探索 | 项目证据 |
| :--- | :--- | :--- |
| 🤖 Agent 应用 | 工具调用、规划状态、MCP 与人工审核 | [出逃计划 ↗](https://github.com/dmety/Travel-Assistant-Agent) · [知序 ↗](https://github.com/dmety/Personal-knowledge-base) |
| 🔗 Java 后端 | Spring Boot 业务服务、持久化、回归测试与系统集成 | [出逃计划 ↗](https://github.com/dmety/Travel-Assistant-Agent) · [Apache Dubbo PR ↗](https://github.com/apache/dubbo/pull/16806) |
| 👁️ 可靠性与实验 | 工业视觉异常检测、反馈错误与可复现实验 | [PatchCore 实验 ↗](https://github.com/dmety/patchcore-feedback-replay) |

持续构建项目，并参与上游开源贡献。

### / TECH STACK · 技术地图

<img src="./assets/tech-stack.svg" width="100%" alt="技术栈：业务与移动端、计算机视觉、Web 交互、云端与知识工作流" />

<sub>这些工具出现在我的公开项目中；点击上方作品链接，可以查看它们如何被使用。</sub>

### / SELECTED WORK · 代表项目

| 项目 | 技术与实践 |
| :--- | :--- |
| [出逃计划 · 旅游助手 ↗](https://github.com/dmety/Travel-Assistant-Agent/tree/main-v2) | 团队项目经理兼开发者。参与 Agent 接入契约、行程状态和硬约束校验、MySQL 持久化及检索改进；用户确认后保存正式行程。 |
| [知序 · 个人知识库 ↗](https://github.com/dmety/Personal-knowledge-base) | 自部署知识库与 MCP 工具，支持来源追溯、AI 草稿、知识关系建议和逐项人工审核。 |

<details>
<summary>其他作品与项目卡片</summary>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/Property_Rights_Trading"><img src="./assets/blocktrade.svg" width="100%" alt="农业产权交易 · BlockTrade" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/Property_Rights_Trading">农业产权交易 · BlockTrade ↗</a></b>
      <p>围绕农业产权交易与确权，连接 Android 客户端、Spring Boot 业务后端与 FISCO BCOS 合约。另含可选 AI 语音 / MCP 服务。</p>
      <sub>Java · Android · Spring Boot · MySQL · Solidity</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/plant-disease-detection"><img src="./assets/plant.svg" width="100%" alt="植物病害识别" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/plant-disease-detection">植物病害识别 ↗</a></b>
      <p>基于 YOLOv8 的桌面识别示例，支持图片、视频和摄像头输入；包含 PySide6 界面、默认模型权重与训练脚本。</p>
      <sub>Python · YOLOv8 · PySide6 · QtFusion</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/human-pose-demo"><img src="./assets/pose.svg" width="100%" alt="人体姿态识别" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/human-pose-demo">人体姿态识别 ↗</a></b>
      <p>独立的计算机视觉演示，包含图片姿态分析与摄像头实时识别脚本，探索关键点检测和姿态可视化。</p>
      <sub>Python · Ultralytics YOLO · PyTorch</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/Personal-knowledge-base"><img src="./assets/knowledge-base.svg" width="100%" alt="知序 · 个人知识库" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/Personal-knowledge-base">知序 · 个人知识库 ↗</a></b>
      <p>可自部署的个人知识库，支持来源追溯、关键词检索、知识关系图、附件与备份；配套 Codex 技能插件辅助收集草稿和提出整理建议，由用户逐项审核。</p>
      <sub>TypeScript · React · Cloudflare D1/R2 · Drizzle ORM · MCP</sub>
    </td>
  </tr>
</table>

</details>

### / RESEARCH EXPERIMENTS · 论文实验

关注工业视觉异常检测的可靠性，研究 PatchCore 记忆库发生单次错误正常反馈更新时，是否会抑制其他工件上原本能够检测到的缺陷告警。

| 实验 | 研究内容 | 实验记录 |
| :--- | :--- | :--- |
| PatchCore · 跨工件缺陷告警丢失 | 在 M²AD 数据集（Car、Cube、Motor）上以固定阈值重放独立反馈事件，分析已检出缺陷的告警丢失及限制记忆库更新的代价。 | [实验代码与数据导出 ↗](https://github.com/dmety/patchcore-feedback-replay) |

<sub>公开仓库支持基于导出的计数与基线分数复现论文表格，无需 GPU；尚未独立验证从原始图像完整复跑。</sub>

### / OPEN SOURCE · 开源贡献

通过 Bug 修复、回归测试和文档改进参与上游开源项目。

**已合并贡献（8 个）**

| 项目 | 贡献内容 | 记录 |
| :--- | :--- | :--- |
| Apache Dubbo | 修复 ISO 8601 小数秒时间戳及 RFC 1123 HTTP Date 中一位数日期的解析问题，补充回归测试 | [PR #16806 ↗](https://github.com/apache/dubbo/pull/16806) · 已合并 |
| Apache Dubbo | 为日期、分钟精度、asctime 和 RFC 1036 等历史日期格式补充 5 个回归用例 | [PR #16812 ↗](https://github.com/apache/dubbo/pull/16812) · 已合并 |
| Microsoft TypeScript | 为 `eval` / `arguments` 类名补充严格模式诊断与回归用例 | [PR #64682 ↗](https://github.com/microsoft/TypeScript/pull/64682) · 已合并 |
| OpenClaw | 澄清前台 Gateway 自动更新与重启行为，修正外部进程监管下的更新指引 | [PR #231057 ↗](https://github.com/openclaw/openclaw/pull/231057) · 已合并 |
| LangGraph Redis | 修正文档中 RedisSaver 的上下文管理用法 | [PR #207 ↗](https://github.com/redis-developer/langgraph-redis/pull/207) · 已合并 |
| awesome-llm-apps | 修复 Release Radar 对非破坏性变更的误报，并补充离线回归测试 | [PR #1664 ↗](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1664) · 已合并 |
| Axios | 澄清 XHR、HTTP 与 Fetch 对自定义超时错误消息的支持差异 | [PR #11620 ↗](https://github.com/axios/axios/pull/11620) · 已合并 |
| JavaGuide | 修正数组转 List 示例的编译错误与泛型类型 | [PR #2976 ↗](https://github.com/Snailclimb/JavaGuide/pull/2976) · 已合并 |

**待审核贡献（5 个，截至 2026-12-30）**

| 项目 | 贡献内容 | 记录 |
| :--- | :--- | :--- |
| LangChain4j | 澄清 Gemini 批量嵌入模型的 `maxRetries` 配置支持 | [PR #7703 ↗](https://github.com/langchain4j/langchain4j/pull/7703) |
| MyBatis | 补充基本类型数组与包装类型数组别名的中英文文档 | [PR #3989 ↗](https://github.com/mybatis/mybatis-3/pull/3989) |
| Vant | 补充底部 Sticky 场景下末行内容避免被遮挡的布局说明 | [PR #14016 ↗](https://github.com/youzan/vant/pull/14016) |
| n8n | 修正 Assistant 初始化向导中的手动沙箱配置文档链接 | [PR #48564 ↗](https://github.com/n8n-io/n8n/pull/48564) |
| hello-algo | 修复六种语言版本中 Java 基数排序的整数溢出问题 | [PR #2080 ↗](https://github.com/krahets/hello-algo/pull/2080) |

<sub>归档：[Dify PR #49257 ↗](https://github.com/langgenius/dify/pull/49257) 已关闭未合并，上游移除了拟重构的测试 fixture。</sub>

<sub>具体评审与合并进度以各 PR 链接的实时状态为准。</sub>

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="Build things that make people curious." />
</p>
