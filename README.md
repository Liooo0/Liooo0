<div align="center">

# 👋 你好，我是 Lio

**AI 应用工程师 · 把 LLM 落到真实业务里，交付有人用、可复现、能验收的系统**

<p>
  <a href="https://liooo0.github.io/lio-blog/"><img src="https://img.shields.io/badge/Blog-暗房技术博客-111827?style=flat-square&logo=astro&logoColor=white" alt="Blog"></a>
  <a href="https://liooo0.github.io/lio-fl5-3d/"><img src="https://img.shields.io/badge/3D_Demo-FL5_Cutaway-dc2626?style=flat-square&logo=threedotjs&logoColor=white" alt="FL5 3D"></a>
  <a href="https://liooo0.github.io/lio-photo-portfolio/"><img src="https://img.shields.io/badge/Photography-十三帧画廊-0f172a?style=flat-square" alt="Photography"></a>
  <a href="https://liooo0.github.io/whale-abyss/"><img src="https://img.shields.io/badge/Play-深潜声呐_H5-0284c7?style=flat-square" alt="Whale Abyss"></a>
  <a href="https://liooo0.github.io/almanac-offline/"><img src="https://img.shields.io/badge/App-纯离线择吉万年历-0f766e?style=flat-square" alt="Almanac Offline"></a>
</p>

</div>

> **工程原则**
> - **确定性与 LLM 分层**：该用规则算分、校验与兜底的绝不交给大模型；LLM 只负责信息抽取、归因解读与自然交互。
> - **零黑盒可验收**：每个核心公开仓库都自带 60 秒本地 Demo、脱敏测试数据与自动化 CI 回归。
> - **真实业务驱动**：在跑的生产系统涵盖 100+ 间房本地收租台账、已交付客户的装修获客 AI 客服、以及 4.7 万条岗位判定全链路工作流。

---

## ⭐ 核心开源项目

| 项目 | 定位 | 工程亮点与实测数据 | CI & 版本 |
| :--- | :--- | :--- | :---: |
| ⚙️ [**jobhunter-engine**](https://github.com/Liooo0/jobhunter-engine) | 确定性岗位匹配打分引擎 | **纯 Python 标准库（零依赖、零 LLM）**；五维加权（30/30/15/15/10）+ 命中/缺口/风险可解释报告；**55 项单测**，`python -S` 隔离验证零依赖 | [![CI](https://github.com/Liooo0/jobhunter-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/jobhunter-engine/actions/workflows/ci.yml)<br>[`v1.1.0`](https://github.com/Liooo0/jobhunter-engine/releases/tag/v1.1.0) |
| 🎯 [**job-fit-skill**](https://github.com/Liooo0/job-fit-skill) | 简历 × JD 评分 Agent Skill | Claude Code 等 Agent 直接调用 `jobhunter-engine` 给出稳定分值，Agent 聚焦缺口归因与面试追问；Python 3.9/3.11/3.13 三版本 CI 实测复现 | [![CI](https://github.com/Liooo0/job-fit-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/job-fit-skill/actions/workflows/ci.yml)<br>[`v1.1.0`](https://github.com/Liooo0/job-fit-skill/releases/tag/v1.1.0) |
| 🎬 [**beatsync-openfilm**](https://github.com/Liooo0/beatsync-openfilm) | 音乐节拍同步剪辑引擎 | BGM 拍点最小二乘精化（消除帧量化漂移）+ 非整数帧率全链路契约（23.976/29.97/59.94）+ 零版权 3 秒 Demo；**206 项测试 / 86% 覆盖率** | [![CI](https://github.com/Liooo0/beatsync-openfilm/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/beatsync-openfilm/actions/workflows/ci.yml)<br>[`v0.2.0`](https://github.com/Liooo0/beatsync-openfilm/releases/tag/v0.2.0) |
| ⚔️ [**llm-arena**](https://github.com/Liooo0/llm-arena) | 模型双盲评测与选型平台 | FastAPI + SQLite + 零构建前端；并发双盲对战、Elo 排行、**LLM Judge 自动四维评判**、流式 **TTFT / TPS / 成本画像** 与推理模型兼容；**63 题 / 181 回答真实选型报告** | [![CI](https://github.com/Liooo0/llm-arena/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/llm-arena/actions/workflows/ci.yml)<br>[`v1.1.0`](https://github.com/Liooo0/llm-arena/releases/tag/v1.1.0) |
| 📊 [**jobintel-dashboard**](https://github.com/Liooo0/jobintel-dashboard) | 求职决策只读仪表盘 | 总览 / **决策洞察 `/insights`** / 趋势 / 明细四页；双 Schema 只读适配器、零依赖自研 SVG 图表、内置 1200 行合成 Demo DB；**34 项测试 + Docker 容器冒烟 CI** | [![CI](https://github.com/Liooo0/jobintel-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/jobintel-dashboard/actions/workflows/ci.yml) [![Docker](https://github.com/Liooo0/jobintel-dashboard/actions/workflows/docker.yml/badge.svg)](https://github.com/Liooo0/jobintel-dashboard/actions/workflows/docker.yml)<br>[`v0.2.0`](https://github.com/Liooo0/jobintel-dashboard/releases/tag/v0.2.0) |
| 🖥️ [**liodesktop**](https://github.com/Liooo0/liodesktop) | AI 行业资讯雷达桌面应用 | Flask + pywebview 桌面工作台：GitHub/HF 追踪、传闻核验台、**SSE 流式多模型问答**、SmartHttp 代理自动降级与**无 Key 离线演示模式**；**146 项测试** | [![CI](https://github.com/Liooo0/liodesktop/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/liodesktop/actions/workflows/ci.yml)<br>[`v0.2.0`](https://github.com/Liooo0/liodesktop/releases/tag/v0.2.0) |
| 🧩 [**boss-zhipin-helper**](https://github.com/Liooo0/boss-zhipin-helper) | AI 求职 Chrome 扩展 | Chrome MV3 扩展（基于 ConsoleSun 开源版本扩展开发）：JD 评分 HUD、公司避坑徽章、多模型回复与 IndexedDB 本地存储；**50 项零依赖单测** | [![CI](https://github.com/Liooo0/boss-zhipin-helper/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/boss-zhipin-helper/actions/workflows/ci.yml)<br>[`v1.0.2`](https://github.com/Liooo0/boss-zhipin-helper/releases/tag/v1.0.2) |

---

## 🛠️ AI 工程基础设施（纯 Python 标准库 · 零依赖）

> 以下 5 个工具全部从日常多 Agent / 本地算力协作生产环境中提炼并脱敏开源，均通过 `python -S` 零第三方依赖隔离验证与 Python 3.11–3.13 多版本 CI。

| 项目 | 定位 | 工程亮点与实测数据 | CI & 版本 |
| :--- | :--- | :--- | :---: |
| 🗂️ [**teamq**](https://github.com/Liooo0/teamq) | 跨工具多 Agent 共享任务板 | 单写者 daemon + SQLite WAL + Unix Socket RPC + Fencing Token + 目录/资源租约冲突拦截 + 8+1 状态机；**20 项端到端验收测试** | [![CI](https://github.com/Liooo0/teamq/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/teamq/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/teamq/releases/tag/v1.0.0) |
| 🛡️ [**public-repo-guard**](https://github.com/Liooo0/public-repo-guard) | 开源发布前 5 层隐私/密钥门禁 | 密钥正则 / 高熵 / 绝对路径 / 敏感文件 / 私有 PII 摘要 5 层门禁 + Git Hooks 自动拦截（暂存区 / 全历史 / 公开仓扫描）；**17 项测试 + 自检 PASS** | [![CI](https://github.com/Liooo0/public-repo-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/public-repo-guard/actions/workflows/ci.yml)<br>[`v2.0.0`](https://github.com/Liooo0/public-repo-guard/releases/tag/v2.0.0) |
| 🔁 [**agent-verify-loop**](https://github.com/Liooo0/agent-verify-loop) | 无监督 Agent 验证闭环外框 | `setsid` 独立进程组强杀防孙子进程泄漏 + 4 MiB 有界输出防 OOM + 失败签名/指标停滞早停 + JSONL 审计日志；**5 项单测** | [![CI](https://github.com/Liooo0/agent-verify-loop/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/agent-verify-loop/actions/workflows/ci.yml)<br>[`v5.0.0`](https://github.com/Liooo0/agent-verify-loop/releases/tag/v5.0.0) |
| 🎮 [**comfy-gpuq**](https://github.com/Liooo0/comfy-gpuq) | 本地 ComfyUI 单写者 GPU 队列 | `fcntl` 独占锁解决多会话并发抢卡换模型 OOM + SSH 自动隧道管理 + 中断自动重排 + 多节点状态汇总；**4 项离线单测** | [![CI](https://github.com/Liooo0/comfy-gpuq/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/comfy-gpuq/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/comfy-gpuq/releases/tag/v1.0.0) |
| 📬 [**ai-rss-mailer**](https://github.com/Liooo0/ai-rss-mailer) | 极简自托管 AI 每日资讯简报 | OPML 订阅源 + 零依赖 RSS/Atom/JSON Feed 抓取 + OpenAI 兼容模型摘要 + SMTP HTML 邮件推送与幂等去重；**6 项离线单测** | [![CI](https://github.com/Liooo0/ai-rss-mailer/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/ai-rss-mailer/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/ai-rss-mailer/releases/tag/v1.0.0) |

---

## ⚡ 创意应用与媒体工作流工具

| 项目 | 定位 | 工程亮点与实测数据 | CI & 版本 |
| :--- | :--- | :--- | :---: |
| 🐳 [**fish-pet**](https://github.com/Liooo0/fish-pet) | 本地语音 AI 桌宠 | 本地 `faster-whisper` ASR → OpenAI 兼容流式 LLM（支持思考气泡）→ `edge-tts` 语音播报 + 原创 SVG 桌宠；**54 项自动化测试**（含 42 项前端轮次隔离单测） | [![CI](https://github.com/Liooo0/fish-pet/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/fish-pet/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/fish-pet/releases/tag/v1.0.0) |
| 📅 [**almanac-offline**](https://github.com/Liooo0/almanac-offline) | 纯离线择吉万年历（1900–2099） | 单文件离线 HTML + 生辰命理/择日规则引擎 + `.ics` 十年展开导出 + 零依赖 LWW 局域网同步与 Docker；[**在线使用 ↗**](https://liooo0.github.io/almanac-offline/) · **96 项测试** | [![CI](https://github.com/Liooo0/almanac-offline/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/almanac-offline/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/almanac-offline/releases/tag/v1.0.0) |
| 📸 [**photo-weather-agent**](https://github.com/Liooo0/photo-weather-agent) | 摄影天气评估与机位推荐 Agent | Open-Meteo 气象规则打分（日出/日落/蓝调时刻）+ 50 精选机位 5km 朝向匹配 + 大风扣分 + 可选 LLM 口语建议静默降级 + Flask API/H5/小程序模板；**8 组离线测试** | [![CI](https://github.com/Liooo0/photo-weather-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/photo-weather-agent/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/photo-weather-agent/releases/tag/v1.0.0) |
| 🖼️ [**lan-image-wall**](https://github.com/Liooo0/lan-image-wall) | 局域网 AI 产物审片墙 | **纯 Python 标准库（零依赖）**：本地目录直扫 + 剪贴板快传去重 + Lightroom 风格 P/X 选片与稳定编号 + 灯箱缩放 + 可选远端 SSH Range 视频流式播放；**4 项离线测试** | [![CI](https://github.com/Liooo0/lan-image-wall/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/lan-image-wall/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/lan-image-wall/releases/tag/v1.0.0) |
| 🎞️ [**auto-edit-openfilm**](https://github.com/Liooo0/auto-edit-openfilm) | 确定性自动粗剪与包装引擎 | 决策层/执行层分离：独立 BGM 能量踩点规划 + OpenFilm 帧制时间线导出 + Pillow 花字/字幕/封面渲染 + 7 种 CC0 程序化音效 + FFmpeg 闪避混音与响度 QC；**13 项测试** | [![CI](https://github.com/Liooo0/auto-edit-openfilm/actions/workflows/ci.yml/badge.svg)](https://github.com/Liooo0/auto-edit-openfilm/actions/workflows/ci.yml)<br>[`v1.0.0`](https://github.com/Liooo0/auto-edit-openfilm/releases/tag/v1.0.0) |

---

## 🏭 真实业务交付（私有生产系统）

> 以下系统涉及真实租客、客户业务或个人求职数据，遵循「业务隐私不出本地」原则保持私有仓库。

- **🏠 租赁收租管理系统（Python · Flask · SQLite）**：个人房东 **100+ 间房**日常在用——租客台账、收租打卡、水电抄表、账单核对与自动化备份，纯内网本地部署。
- **🏗️ 装修获客 AI 客服 · Renovation Bot（Flask · DeepSeek · 规则引擎 · 钉钉）**：已交付本地装修客户，采用「LLM 结构化抽取 → 规则引擎意向打分 → 钉钉实时推送高意向线索」确定性架构，25 项离线黄金样本回归全绿（[复盘笔记](https://liooo0.github.io/lio-blog/)）。
- **🎯 自动化求职执行流水线（Python · SQLite）**：累计完成 **4.7 万条**岗位判定与近 **2,000 次**有效投递（含限速、熔断与失败追踪），其核心评分模块已剥离脱敏并开源为 [`jobhunter-engine`](https://github.com/Liooo0/jobhunter-engine)。

---

## ⚡ 60 秒本地验证（免 API Key）

不听介绍，直接跑代码看结果：

```bash
# 1. 零依赖岗位匹配引擎 + Agent Skill（完全离线，输出与 expected-output.txt 逐字一致）
git clone https://github.com/Liooo0/job-fit-skill.git && cd job-fit-skill && bash example/run_demo.sh

# 2. 音乐节拍同步剪辑引擎（3 秒纯合成素材跑通分析 → 规划 → 契约校验）
git clone https://github.com/Liooo0/beatsync-openfilm.git && cd beatsync-openfilm && pip install -e . && python3 examples/quickstart_demo.py

# 3. 求职决策仪表盘（内置 1200 行脱敏 Demo DB，一键启动四页看板）
git clone https://github.com/Liooo0/jobintel-dashboard.git && cd jobintel-dashboard && docker compose up --build

# 4. 开源发布前 5 层隐私与密钥门禁（零依赖，对仓库 HEAD 立即自检）
git clone https://github.com/Liooo0/public-repo-guard.git && cd public-repo-guard && python3 public_repo_guard.py --mode=head --path .
```

---

## 📸 实景截图

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/Liooo0/llm-arena">
        <img src="https://raw.githubusercontent.com/Liooo0/llm-arena/main/docs/screenshots/index.png" alt="LLM Arena 双盲评测" width="100%">
      </a>
      <br><sub><b>LLM Arena</b> · 多模型并发双盲对战与性能画像</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/Liooo0/jobintel-dashboard">
        <img src="https://raw.githubusercontent.com/Liooo0/jobintel-dashboard/main/docs/screenshots/index.png" alt="JobIntel 决策仪表盘" width="100%">
      </a>
      <br><sub><b>JobIntel Dashboard</b> · 零依赖 SVG 图表与投递漏斗总览</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://liooo0.github.io/lio-fl5-3d/">
        <img src="https://raw.githubusercontent.com/Liooo0/lio-fl5-3d/main/shots/release/shot-exterior-release.png" alt="FL5 3D 交互展示" width="100%">
      </a>
      <br><sub><b>FL5 3D Cutaway</b> · 纯 Three.js 离线机械透视与涂装系统</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://liooo0.github.io/lio-blog/">
        <img src="https://raw.githubusercontent.com/Liooo0/lio-blog/main/public/project-media/renovation-customer-demo.png" alt="Renovation Bot 客户演示页" width="100%">
      </a>
      <br><sub><b>Renovation Bot</b> · 装修获客 AI 客服演示界面（脱敏数据）</sub>
    </td>
  </tr>
</table>

---

## 🎮 交互作品与在线站点

| 项目 | 在线体验 | 简介 |
| :--- | :---: | :--- |
| 🏎️ [**FL5 3D Cutaway**](https://github.com/Liooo0/lio-fl5-3d) | [**打开 3D 展厅 ↗**](https://liooo0.github.io/lio-fl5-3d/) | Civic Type R (FL5) 交互式 3D 机械透视、X 光/爆炸视图与痛车涂装（纯 Three.js，完全离线） |
| 🐋 [**Whale Abyss**](https://github.com/Liooo0/whale-abyss) | [**直接试玩 ↗**](https://liooo0.github.io/whale-abyss/) | 深海声呐弹幕幸存者 H5 小游戏：局内构筑三选一 + 打捞收集 + 每日挑战（纯原生 Canvas） |
| 📸 [**《十三帧》摄影集**](https://github.com/Liooo0/lio-photo-portfolio) | [**在线看展 ↗**](https://liooo0.github.io/lio-photo-portfolio/) | 个人延时 / 日出 / 星空摄影作品集：3D 暗房画廊、EXIF 解析与 Leaflet 机位地图 |
| 📝 [**Lio 的博客**](https://github.com/Liooo0/lio-blog) | [**阅读文章 ↗**](https://liooo0.github.io/lio-blog/) | Astro + Tailwind CSS 暗房视觉技术博客，记录系统复盘与工程笔记 |
| 🧭 [**效率导航站**](https://github.com/Liooo0/lio-nav) | [**打开导航 ↗**](https://liooo0.github.io/lio-nav/) | 零依赖纯静态单页工具导航 + PWA 离线支持 |

---

## 🧰 技术栈与工程习惯

- **后端与数据**：Python · FastAPI · Flask · asyncio · SQLite（WAL 单写者 / 只读分离 / 契约校验）· Unix Socket RPC · Docker
- **AI 应用工程**：多供应商 LLM 接入（DeepSeek / Qwen / GLM / Kimi / Ollama）· LLM 抽取 + 规则打分分层架构 · 模型评测（Elo / 双盲 / LLM Judge / TTFT·TPS）· Agent Skill 设计
- **客户端与可视化**：Chrome Extension MV3 · pywebview 桌面应用 · 原生前端零构建 · 自研 SVG 图表 · Three.js / HTML5 Canvas
- **工程质量**：pytest / `node --test` · ruff · GitHub Actions 多版本 CI & 容器冒烟 · 敏感数据与密钥隔离门禁

---

<div align="center">
  <sub>🚗 手动挡（GK5）· 📸 摄影与延时 · 🖥️ 本地大模型 · 🎮 CS2 / PUBG &nbsp;|&nbsp; 📮 交流欢迎提 Issue 或在 <a href="https://liooo0.github.io/lio-blog/">博客</a> 留言</sub>
</div>
