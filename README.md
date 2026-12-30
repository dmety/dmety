<p align="center"><a href="https://github.com/dmety/dmety/blob/main/README.zh-CN.md">简体中文 ↗</a> &nbsp; / &nbsp; <b>English</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/header.svg" width="100%" alt="dmety — AI, interfaces and creative experiments" />
</p>

<p align="center">
  <b>Building AI agents for real workflows.</b><br />
  Exploring agent applications, Java backend engineering and reliability.
</p>

<p align="center">
  <a href="https://github.com/dmety?tab=repositories">Explore projects ↗</a> &nbsp;·&nbsp;
  <a href="https://github.com/dmety/Personal-knowledge-base">Zhixu · Knowledge Base ↗</a> &nbsp;·&nbsp;
  <a href="https://github.com/dmety/Travel-Assistant-Agent">Travel Assistant ↗</a>
</p>

---

### / IDENTITY · WHAT I BUILD

Hi, I'm **dmety**. I focus on **AI agent applications × Java backend engineering × reliability**, with an interest in verifiable tool calls, state constraints and regression tests for real workflows.

| Focus | What I explore | Project evidence |
| :--- | :--- | :--- |
| 🤖 Agent applications | Tool calling, planning state, MCP and human review | [Travel Assistant ↗](https://github.com/dmety/Travel-Assistant-Agent) · [Zhixu ↗](https://github.com/dmety/Personal-knowledge-base) |
| 🔗 Java backend | Spring Boot services, persistence, regression testing and system integration | [Travel Assistant ↗](https://github.com/dmety/Travel-Assistant-Agent) · [Apache Dubbo PR ↗](https://github.com/apache/dubbo/pull/16806) |
| 👁️ Reliability & research | Industrial visual anomaly detection, feedback errors and reproducible experiments | [PatchCore experiments ↗](https://github.com/dmety/patchcore-feedback-replay) |

Building projects and contributing to upstream open source.

### / TECH STACK · TOOLS IN MY PROJECTS

<img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/tech-stack.svg" width="100%" alt="Technology stack: systems and mobile, computer vision, web interaction, cloud and knowledge workflows" />

<sub>These tools appear in my public projects. Follow the project links above to see how they are used.</sub>

### / SELECTED WORK

| Project | Engineering focus |
| :--- | :--- |
| [Travel Assistant ↗](https://github.com/dmety/Travel-Assistant-Agent/tree/main-v2) | Team project lead and developer. Contributed to agent integration contracts, itinerary state and hard-constraint validation, MySQL persistence, and retrieval improvements. Plan drafts require user confirmation before saving. |
| [Zhixu · Knowledge Base ↗](https://github.com/dmety/Personal-knowledge-base) | Self-hosted knowledge workspace and MCP tools, with source provenance, AI-assisted drafts, relationship suggestions and item-by-item human review. |

<details>
<summary>More projects and visual cards</summary>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/Property_Rights_Trading"><img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/blocktrade.svg" width="100%" alt="Agricultural Rights · BlockTrade" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/Property_Rights_Trading">Agricultural Rights · BlockTrade ↗</a></b>
      <p>An agricultural property trading and ownership platform connecting Android, Spring Boot and FISCO BCOS contracts, with an optional AI voice / MCP service.</p>
      <sub>Java · Android · Spring Boot · MySQL · Solidity</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/plant-disease-detection"><img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/plant.svg" width="100%" alt="Plant Disease Detection" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/plant-disease-detection">Plant Disease Detection ↗</a></b>
      <p>A YOLOv8 desktop detection demo supporting images, video and camera input. Includes a PySide6 interface, default model weights and training scripts.</p>
      <sub>Python · YOLOv8 · PySide6 · QtFusion</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/human-pose-demo"><img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/pose.svg" width="100%" alt="Human Pose Detection" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/human-pose-demo">Human Pose Detection ↗</a></b>
      <p>A standalone computer vision demo with image pose analysis and real-time camera scripts, exploring keypoint detection and pose visualization.</p>
      <sub>Python · Ultralytics YOLO · PyTorch</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dmety/Personal-knowledge-base"><img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/knowledge-base.svg" width="100%" alt="Zhixu · Knowledge Base" /></a>
      <br /><br />
      <b><a href="https://github.com/dmety/Personal-knowledge-base">Zhixu · Knowledge Base ↗</a></b>
      <p>A self-hosted knowledge workspace with source-linked search, knowledge graphs, attachments and backups. A companion Codex skills plugin supports AI drafts and organization suggestions for human review.</p>
      <sub>TypeScript · React · Cloudflare D1/R2 · Drizzle ORM · MCP</sub>
    </td>
  </tr>
</table>

</details>

### / RESEARCH EXPERIMENTS

I study the reliability of industrial visual anomaly detection, with a focus on how a single erroneous normal-feedback update to a PatchCore memory bank can suppress defect alarms on other specimens.

| Experiment | Research focus | Reproducibility |
| :--- | :--- | :--- |
| PatchCore · Cross-specimen alarm loss | Replay isolated feedback events on M²AD (Car, Cube and Motor) at a fixed threshold; evaluate the loss of previously detected defect alarms and the trade-off of limiting memory updates. | [Experimental code and data exports ↗](https://github.com/dmety/patchcore-feedback-replay) |

<sub>The public repository reproduces the reported tables from exported counts and baseline scores without a GPU. An independent rerun from raw images has not been verified.</sub>

### / OPEN SOURCE

I contribute bug fixes, regression tests and documentation improvements to upstream open-source projects.

**Merged contributions (8)**

| Project | Contribution | Record |
| :--- | :--- | :--- |
| Apache Dubbo | Fix ISO 8601 fractional-second timestamps and single-digit RFC 1123 HTTP Date header parsing; add regression tests | [PR #16806 ↗](https://github.com/apache/dubbo/pull/16806) · Merged |
| Apache Dubbo | Add five regression cases for legacy date formats, including date-only, minute-precision, asctime and RFC 1036 inputs | [PR #16812 ↗](https://github.com/apache/dubbo/pull/16812) · Merged |
| Microsoft TypeScript | Add strict-mode diagnostics and regression cases for class names `eval` / `arguments` | [PR #64682 ↗](https://github.com/microsoft/TypeScript/pull/64682) · Merged |
| OpenClaw | Clarify automatic-update restarts for foreground Gateways and correct the externally supervised update workflow | [PR #231057 ↗](https://github.com/openclaw/openclaw/pull/231057) · Merged |
| LangGraph Redis | Fix the documented context-manager usage of RedisSaver | [PR #207 ↗](https://github.com/redis-developer/langgraph-redis/pull/207) · Merged |
| awesome-llm-apps | Avoid false breaking-change alerts in Release Radar and add offline regression tests | [PR #1664 ↗](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1664) · Merged |
| Axios | Clarify XHR/HTTP vs. Fetch support for custom timeout messages | [PR #11620 ↗](https://github.com/axios/axios/pull/11620) · Merged |
| JavaGuide | Correct compilation errors and generic types in array-to-List examples | [PR #2976 ↗](https://github.com/Snailclimb/JavaGuide/pull/2976) · Merged |

**Open contributions (5, as of 2026-12-30)**

| Project | Contribution | Record |
| :--- | :--- | :--- |
| LangChain4j | Clarify `maxRetries` support for Gemini batch embeddings | [PR #7703 ↗](https://github.com/langchain4j/langchain4j/pull/7703) |
| MyBatis | Document primitive and boxed array aliases in the English and Chinese guides | [PR #3989 ↗](https://github.com/mybatis/mybatis-3/pull/3989) |
| Vant | Document bottom spacing to keep the last row visible with a bottom Sticky | [PR #14016 ↗](https://github.com/youzan/vant/pull/14016) |
| n8n | Fix the manual sandbox setup documentation link in Assistant onboarding | [PR #48564 ↗](https://github.com/n8n-io/n8n/pull/48564) |
| hello-algo | Prevent integer overflow in Java radix sort across six language editions | [PR #2080 ↗](https://github.com/krahets/hello-algo/pull/2080) |

<sub>Archived: [Dify PR #49257 ↗](https://github.com/langgenius/dify/pull/49257) was closed without merging after upstream removed the test fixtures targeted by the refactor.</sub>

<sub>Follow each PR link for its current review and merge status.</sub>

<p align="center">
  <img src="https://raw.githubusercontent.com/dmety/dmety/main/assets/footer.svg" width="100%" alt="Build things that make people curious." />
</p>
