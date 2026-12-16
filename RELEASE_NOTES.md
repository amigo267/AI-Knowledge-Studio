## ⚡ AI Knowledge Studio v1.1.1（Windows & macOS 双平台原生桌面版）

面向个人知识工作者、研发与运维工程师、备考学子与小微团队打造的**零配置、纯本地、轻量级 Windows & macOS 双平台 AI 知识库桌面工作台**。

无需安装 Docker、无需配置 Python 环境、无需部署重型向量数据库，解压或安装即可直接绑定任意本地文件夹并开始精准问答。

---

### 📦 下载与安装说明（3 秒选对版本）

请按系统直接选择下方 **3 个主力推荐包**（完整哈希校验值见 `SHA256SUMS.txt`）：

| 平台 | 推荐下载文件名 | 国内高速直链（阿里云 OSS） | 适用人群 |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | **`AI_Knowledge_Studio_Setup_v1.0.exe`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/AI_Knowledge_Studio_Setup_v1.0.exe) | **⭐ 推荐 Windows 大众用户**：标准安装向导，自动创建桌面快捷方式 |
| **Windows (x64)** | **`LocalKnowledgeAI_v1.0_Portable.zip`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI_v1.0_Portable.zip) | **Windows 绿色便携版**：解压双击 `LocalKnowledgeAI.exe` 直接运行，免安装 |
| **macOS (M1–M4)** | **`LocalKnowledgeAI-macOS-arm64-v1.1.1.dmg`** | [点此高速下载](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.1.dmg) | **⭐ 推荐所有 Mac (Apple Silicon) 用户**：拖入 Applications 即用，内置原生桌面窗口 |

<details>
<summary>⚙️ 进阶 / 极客选项：macOS 无界面本地 Web 服务版 & 校验文件（普通 Mac 用户请直接下载上方 .dmg）</summary>

- **macOS 绿色 Web 服务版 (`LocalKnowledgeAI-macOS-arm64-v1.1.1-WebService.zip`)**：[阿里云 OSS 直链](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/LocalKnowledgeAI-macOS-arm64-v1.1.1-WebService.zip)（仅适合习惯在终端运行 `启动Web服务版.command` + 浏览器使用的极客用户；普通用户直接用 `.dmg` 即可）
- **全平台 SHA-256 校验文件 (`SHA256SUMS.txt`)**：[阿里云 OSS 直链](https://soure.oss-cn-hangzhou.aliyuncs.com/soft/knowledge/SHA256SUMS.txt)

</details>

---

### 🛡️ 首次打开 10 秒放行图解（Windows 蓝屏 / macOS 拦截必看）

> 独立开发软件暂未购买高价商业 EV / Apple \$99 年费签名证书，首次运行遇到系统安全拦截属于**正常现象**，按图 2 步放行一次即可永久直开：

![首次打开 10 秒放行指南](https://raw.githubusercontent.com/amigo267/AI-Knowledge-Studio/main/assets/install_bypass_guide.png)

- **Windows**：遇到蓝色「Windows 已保护你的电脑」→ 点左侧 **`更多信息`** → 点底部 **`仍要运行`**（仅首次需要）。
- **macOS (M1–M4)**：先将 `LocalKnowledgeAI.app` 拖进 **Applications（应用程序）**，若提示「已损坏 / 无法验证开发者」（切勿移到废纸篓）：
  - **推荐（兼容 macOS 13/14/15 Sequoia）**：打开「终端」粘贴执行一行命令后双击图标即可：
    ```bash
    xattr -cr /Applications/LocalKnowledgeAI.app
    ```
  - **鼠标点选方式**：打开「系统设置 → 隐私与安全性」滚到底部点击 **`仍要打开`**。

---

### 🆕 v1.1.1 & v1.1.0 重点更新

- **全新支付宝官方收银直连 & 免粘贴自动激活 (`v1.1.1`)**：升级中心直连支付宝官方收银台（免注册登录，付款 1 秒自动发放授权码），完成付款后切回软件窗口即可自动认领并完成本机离线授权激活，同时支持凭支付宝账单号 24 小时自助找回。
- **全新支持 macOS（Apple Silicon `arm64`）**：原生 WKWebView 桌面 `.app` + `--web` 纯本地 Web 服务双模式；自动适配原生 Finder 选择知识库目录、原生唤起 Obsidian / Typora / 默认编辑器，数据持久化隔离至 `~/Library/Application Support/LocalKnowledgeAI/`；内置完整 `certifi` CA 根证书链，根治独立包在无 Homebrew 环境下的 HTTPS 校验异常。
- **Windows 0.1 秒瞬出原生启动卡片 & 关闭秒退锁**：双击后 ~0.12s 居中瞬出主题加载卡片（早于 WebView2 加载），彻底消除冷启动无反馈感；关闭窗口瞬间释放单实例互斥锁，支持秒关秒开一击即启。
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
