# Claude Code CLI 安裝與基本教學

本教學介紹如何安裝 Claude Code CLI（命令列工具）、登入，並在專案中開始使用。

## 1. 安裝 CLI

請依照你使用的終端機，複製對應指令：

**Windows PowerShell**（建議）：

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows 命令提示字元（CMD）**：

```bat
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

**macOS、Linux 或 WSL**：

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

安裝完成後，關閉並重新開啟終端機，再輸入以下指令確認安裝成功：

```text
claude --version
```

如果顯示版本號，就代表安裝成功。Windows 原生環境也可以先安裝 [Git for Windows](https://git-scm.com/downloads/win)，讓 Claude Code 使用 Bash；沒有安裝時仍可使用 PowerShell。

> CLI 使用需要支援 Claude Code 的帳號或服務，例如 Claude 付費方案、Claude Console API 點數，或公司提供的支援服務。一般免費方案不包含 Claude Code 使用額度。詳情請看[官方安裝說明](https://code.claude.com/docs/en/setup)。

## 2. 在專案中啟動並登入

先用終端機切換到你的專案資料夾，再啟動 Claude Code。以下是 Windows 範例，請把路徑換成自己的專案位置：

```powershell
cd C:\Users\你的帳號\Projects\你的專案
claude
```

第一次啟動時，依畫面指示在瀏覽器登入並授權。登入完成後，Claude Code 就會在目前的專案資料夾中工作；之後重新開啟專案時，也要從該專案資料夾執行 `claude`。

## 3. 基本操作

進入 Claude Code 後，直接用一般文字描述需求即可，例如：

| 目的 | 可以這樣輸入 |
|---|---|
| 先了解專案 | `請說明這個專案的用途、主要技術和資料夾結構，先不要修改檔案。` |
| 使用本工具包規劃新功能 | `我要新增會員登入功能，請依本專案的規則先寫實作計畫。` |
| 修正問題 | `登入時輸入錯誤密碼會顯示空白頁，請先找出原因並說明，再提出修正方式。` |
| 審查修改 | `請用 change-reviewer 和 spec-reviewer 審查這次修改。` |
| 執行資安審查 | 輸入 `/sec-review` |

Claude 可能會要求你核准讀檔、修改檔案或執行指令；先看清楚操作內容，再選擇是否同意。複雜需求可以先請它分析或寫計畫，不必一開始就要求修改。

常用的 CLI 內指令：

| 指令 | 用途 |
|---|---|
| `/help` | 查看可用指令 |
| `/clear` | 開始新的對話 |
| `/exit` | 離開 Claude Code |

也可以在終端機輸入 `claude --help` 查看啟動選項。若本工具包已安裝，輸入 `/` 後應可找到 `impl-plan`、`skill-critique` 和 `sec-review` 等技能。
