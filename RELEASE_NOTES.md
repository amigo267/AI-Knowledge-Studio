## ⚡ AI Knowledge Studio v1.1.0（新增 macOS 原生支持！）

面向个人知识工作者、研发与运维工程师、备考学子与小微团队打造的**零配置、纯本地、轻量级 Windows & macOS 双平台 AI 知识库桌面工作台**。

无需安装 Docker、无需配置 Python 环境、无需部署重型向量数据库，解压或安装即可直接绑定任意本地文件夹并开始精准问答。

---

### 📦 下载与安装说明

请从下方 **Assets** 中按系统选择下载（完整校验值见 `SHA256SUMS.txt`）：

| 平台 | 文件名 | 交付形态 | 适用人群与说明 |
| :--- | :--- | :--- | :--- |
| **macOS (M1–M4)** | **`LocalKnowledgeAI-macOS-arm64-v1.1.0.dmg`** | macOS 桌面安装镜像 | **推荐 Mac 用户**：拖拽 `LocalKnowledgeAI.app` 到 Applications；内置原生 WKWebView 窗口、Web 服务启动脚本与首次防拦截一键修复脚本 |
| **macOS (M1–M4)** | **`LocalKnowledgeAI-macOS-arm64-v1.1.0-WebService.zip`** | macOS 绿色 Web 服务版 | **推荐极客 / 服务党**：免安装，解压后右键打开 `启动Web服务版.command` 直接起本地服务并在默认浏览器使用 |
| **Windows (x64)** | **`AI_Knowledge_Studio_Setup_v1.0.exe`** | Windows 标准安装包 | **推荐大众用户**：标准安装向导，自动创建桌面快捷方式与卸载入口 |
| **Windows (x64)** | **`LocalKnowledgeAI_v1.0_Portable.zip`** | Windows 绿色便携版 | **推荐极客 / 便携党**：解压后双击 `LocalKnowledgeAI.exe` 直接运行，免安装无残留 |

> 🍎 **macOS 首次打开防拦截提示**（无 Apple \$99/年公证证书时的正常 Gatekeeper 提示）：
> - **一键修复**：右键点击包内附带的 `首次打开防拦截一键修复.command` → 打开，自动放行并启动；
> - **命令行方式**：打开终端执行 `xattr -cr /Applications/LocalKnowledgeAI.app`，随后正常双击图标即可。
>
> 🚀 **国内高速镜像下载（阿里云 OSS，Windows & macOS 全平台）**（如 GitHub 下载较慢）：
> - **macOS 桌面安装镜像 (M1–M4)**：https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.0.dmg
> - **macOS 绿色 Web 服务版 (M1–M4)**：https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.0-WebService.zip
> - **Windows 标准安装版 (x64)**：https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/AI_Knowledge_Studio_Setup_v1.0.exe
> - **Windows 绿色便携版 (x64)**：https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI_v1.0_Portable.zip
> - **全平台校验值 (`SHA256SUMS.txt`)**：https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/SHA256SUMS.txt

---

### 🆕 v1.1.0 重点更新

- **全新支持 macOS（Apple Silicon `arm64`）**：原生 WKWebView 桌面 `.app` + `--web` 纯本地 Web 服务双模式；自动适配原生 Finder 选择知识库目录、原生唤起 Obsidian / Typora / 默认编辑器，数据持久化隔离至 `~/Library/Application Support/LocalKnowledgeAI/`。
- **按文件增量倒排热更新（提速 175 倍）**：千篇文档单文件修改热更新仅 ~9ms，未变动文件零重解析、零重分词。
- **轻量领域同义词 DisMax 查询扩展**：零外部依赖纯内存双向同义词补全（如搜「网关超时」召回「502/504/Nginx」，搜「机器卡死」命中「CPU/高负载」），兼顾字面精确与口语意图。
- **内置高对比度多主题引擎**：支持清爽亮白、护眼暖米、豆沙护眼绿、深邃星空蓝、极夜黑与自由拾色器自定义背景色。

---

### ✨ 核心亮点

- **零依赖极轻客户端**：约 40~57MB，无 Docker、无外部向量数据库，低配轻薄本流畅运行。
- **内置免费体验通道（免 Key 开箱即用）**：默认开箱即用；同时内置 DeepSeek、通义千问、智谱 GLM、OpenAI、Claude、Gemini 等 **14 款主流模型**预设，并原生支持 **本地 Ollama（免 Key 纯物理断网）**。
- **18 种本地格式原生解析**：支持 `.md`、`.excalidraw`、`.docx`、`.xlsx`、`.csv`、`.pdf`、`.sql`、`.yaml`、`.json`、`.py`、`.conf`、`.ini`、`.sh`、`.toml` 等格式。
- **独家 Excalidraw 架构图拓扑反解**：自动解析 `.excalidraw` / `.excalidraw.md` 节点与箭头流转链路，支持滚轮无极缩放、表格视图及一键联动 Obsidian 编辑。
- **12 套行业专家角色模板**：覆盖通用知识库、后端接口架构、前端工程、SRE 运维排障、数据工程 DBA、安全合规审计、产品 PRD、测试验收、企业新人带教等场景。
