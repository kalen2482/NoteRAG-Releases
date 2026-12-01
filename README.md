# NoteRAG Releases

**NoteRAG** 是一款专为 **桌面版 Microsoft OneNote** 打造的**本地优先（Local-First）AI 个人知识库与原生 Markdown / Notion 组件增强套件**。

本仓库仅用于托管 NoteRAG 官方发行安装包（`免费版（内测用户）`）、`SHA256SUMS.txt` 校验文件及版本更新说明，客户端内置在线更新也直接对接本仓库。

---

## 界面与效果预览

### 1. OneNote 原生「NoteRAG」功能区 · 行内富文本 / 多色提示框 / 任务清单 + AI 侧边栏
![NoteRAG 原生 Markdown 与功能区展示](images/01-markdown-overview.png)

### 2. 紫底表头表格 · 多语言语法高亮代码框 + AI 页面总结
![NoteRAG 表格代码框与 AI 总结展示](images/02-table-code-ai-summary.png)

### 3. 本地离线向量知识库与模型配置
<table>
  <tr>
    <td align="center" width="50%">
      <img src="images/03-knowledge-base.png" width="320" alt="本地向量知识库管理" /><br />
      <sub>本地向量知识库：按笔记本查看收录与增量同步状态</sub>
    </td>
    <td align="center" width="50%">
      <img src="images/04-settings.png" width="320" alt="AI 服务与本地向量模型设置" /><br />
      <sub>系统设置：云端 API / Ollama、BGE 离线 / Qwen3 模型切换</sub>
    </td>
  </tr>
</table>

---
## 下载与校验

- **最新版本下载**：[Releases · Latest](https://github.com/kalen2482/NoteRAG-Releases/releases/latest)
- **安装包文件名**：`NoteRAG-Setup-<version>-FreeBeta.exe`
- **SHA-256 完整性校验**：每个 Release 均附带 `SHA256SUMS.txt`，可在 PowerShell 中核对：

```powershell
Get-FileHash .\NoteRAG-Setup-1.0.1-FreeBeta.exe -Algorithm SHA256
```

---

## 核心特性

1. **本地优先 AI 知识库与精准溯源问答**：
   - 安装包内置 **`BGE-Base-zh-v1.5`** 离线中文向量模型与 `llama.cpp` 推理组件，开箱无需联网即可完成本地向量化；同时支持可选 **`Qwen3-Embedding-0.6B`** 或自定义云端 Embedding 服务。
   - 支持 **全部笔记 / 当前页** 双问答作用域；每条回答底部均带 **「📄 来源笔记 ↗」**，点击即可直接激活已有 OneNote 窗口并跳转到原文页；还支持 **「⬅ 插入到笔记」** 以原生排版直接写回 OneNote。
2. **OneNote 功能区原生「NoteRAG」四大功能组**：
   - **AI 笔记助手**：AI 侧边栏、总结本页、提取待办、AI 润色。
   - **Markdown 原生支持**：实时 Markdown（按回车原地转为标题/列表/待办/表格/提示块/代码框/公式）、粘贴 MD（`Ctrl+Shift+V`）、选区转排版（`Ctrl+Shift+M`）、复制为 MD（`Ctrl+Shift+C`）。
   - **Notion 快捷组件**：语法高亮代码框（Python / SQL / JS / C# / Shell）、信息/警告提示框、紫底表头漂亮表格、页内目录。
   - **整理与系统**：一键合并碎断行、增量同步知识库、加载项自检与修复。
3. **现代 WebView2 侧边栏与多屏磁吸**：
   - 支持左右吸附桌面版 OneNote、混合 DPI 多屏适配、浅/深色主题自动跟随、实时显示 `分区 › 页名` 面包屑。
4. **隐私与安全**：
   - 本地知识库索引与 Markdown 副本均保存在本机；API Key 与本地引擎口令使用 Windows **DPAPI** 加密存储；支持配置本机 **Ollama** 全离线运行。
5. **在线更新与一键诊断**：
   - 设置页一键检查 GitHub Releases 更新并自动校验 SHA-256 升级；提供 **「🩺 一键诊断」+「📋 一键复制」** 生成脱敏环境排障报告。

---

## 系统要求

| 项目 | 最低 / 推荐配置 |
| :--- | :--- |
| **操作系统** | Windows 10（1809+）或 Windows 11（64 位 x64） |
| **OneNote 版本** | **Office 桌面版 OneNote**（2016 / 2019 / 2021 / 2024 / Microsoft 365；**不支持**商店版 UWP OneNote） |
| **运行库** | .NET Framework 4.6.2+（推荐 4.8/4.8.1）与 Microsoft Edge WebView2 Runtime |
| **CPU** | 支持 AVX2 指令集的 x64 处理器（不支持时可使用云端 Embedding 或 Ollama） |
| **大模型接口** | OpenAI 兼容云端 API（默认支持 DeepSeek）或本机 Ollama |

---

## 安装与快速上手

1. **安装前先关闭** 正在运行的桌面版 OneNote 与旧版 NoteRAG。
2. 运行下载的 `NoteRAG-Setup-1.0.1-FreeBeta.exe`，保持勾选 **「向 OneNote 注册 NoteRAG 加载项」**，按向导完成安装。
3. 打开 **「设置 → AI 对话模型服务」** 填写你的 API Key（或勾选本机 Ollama）并点击 **「测试连接」→「保存设置」**。
4. 打开 **「知识库 → 一键增量同步」** 完成本地索引，即可在右侧栏或 OneNote 顶部 **`NoteRAG`** 选项卡开始使用。

### 常用快捷键

- `Ctrl + Shift + V`：将剪贴板 Markdown 以原生样式粘贴进 OneNote
- `Ctrl + Shift + M`：将选中的原始 Markdown 文本转为原生排版
- `Ctrl + Shift + C`：将当前 OneNote 页面反向导出并复制为 Markdown

---

## 在线更新与问题反馈（一键诊断）

- **在线升级**：已安装 `v1.0.0` 的内测用户，请打开侧边栏 **「设置 → 软件版本与在线更新 → 🔄 检查更新 → ⬇️ 下载并安装更新」**，即可自动升级至 `v1.0.1`。
- **问题反馈**：若遇到任何启动或加载项异常，请进入 **「设置 → 外观、诊断与合规信息 → 🩺 一键诊断 → 📋 一键复制」**，将复制出的脱敏诊断信息发给我们（报告已自动剥离笔记内容、API Key 与所有密钥）。

---

## 常见问题

1. **OneNote 顶部没有出现 `NoteRAG` 选项卡？**
   - 确认使用的是 **Office 桌面版 OneNote**（非商店版），然后在侧边栏 **「设置 → 🔧 一键修复加载项」** 点击修复后重启 OneNote。
2. **提示本地引擎退出码 2？**
   - 请升级至 **`v1.0.1`** 或以上版本（已内置分词词典并支持受限安装目录自动兜底至 `%LOCALAPPDATA%\NoteRAG\engine-data\`）。
3. **卸载会删除我的笔记吗？**
   - 不会。卸载仅清理空目录，不会删除你的 OneNote 笔记、导出副本或非空本地知识库。

---

## 更新日志

### v1.0.1（免费版 · 内测用户）
- **修复**：内置 `gojieba` 分词词典并在启动时自动注入 `JIEBA_DICT_DIR`（含中文路径 8.3 短路径兼容），彻底解决部分电脑本地引擎因缺少词典路径而 `panic` 秒退（退出码 2）的问题。
- **加固**：新增数据目录写权限探测与 `%LOCALAPPDATA%\NoteRAG\engine-data\` 自动兜底机制，实时采集脱敏 `engine.log` 与准确错误原因。
- **新增**：设置页 **「🩺 一键诊断」** 与 **「📋 一键复制」** 功能。

### v1.0.0（免费版 · 内测用户首发）
- 首发 `免费版（内测用户）`，内置 `BGE-Base-zh-v1.5` 离线向量库、GitHub Releases 在线更新、OneNote 原生加载项与实时 Markdown 引擎。