# Dev Orchestrator

**在同一個地方啟動、停止和查看電腦上的開發專案。**

它會分配每個專案一個連接埠（網址裡的數字，例如 `localhost:3001`），並用 [PM2](https://pm2.keymetrics.io/)（讓程式持續執行的工具）執行。你可以用網頁儀表板操作，或直接用白話請 Claude Code 幫忙。介面是中文。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/dev-orchestrator/issues)

<img src="assets/logo.svg" alt="Dev Orchestrator 標誌" width="120">

這是個人工具，只在你自己的電腦上執行。

## 你可以做什麼

- **登記專案**：儲存每個專案的資料夾和啟動指令。
- **分配空的連接埠**：前端用 3001 到 3099，後端用 8000 到 8099。
- **控制專案**：啟動、停止、重啟單一專案或全部。
- **看 log**：查看每個專案輸出的訊息。
- **交給 Claude**：透過 MCP（Model Context Protocol，讓 Claude 使用本機工具的方式）提供 10 個工具。

## 使用前請先知道

- **登記專案會寫入檔案。** 它會在該專案資料夾建立 `.env.local`，**同名檔案會被覆蓋**，請先備份。
- **它會執行你存下的指令。** 只登記你信任的指令。
- **它不會自動找虛擬環境。** Python 專案請在啟動指令裡寫程式的完整路徑。

## 怎麼做到的

- **連接埠檢查三件事**：紀錄上沒人用，電腦上不一定空著。程式先跳過保留和已分配的號碼，再[實際連線看有沒有程式在用](src/core/port_manager.py)。
- **什麼啟動指令都能跑**：每個專案啟動方式不同。程式[把你的指令交給 PM2 底下的 shell 執行](src/core/process_controller.py)，並用 `PORT` 傳入分配到的連接埠。
- **留退路**：所有專案都記在一個檔案。儲存專案變更前，程式[先複製一份，保留最近 10 份](src/core/project_registry.py)。
- **兩個入口看同一份清單**：儀表板和 Claude 用同一個檔案。Claude 的工具[每次收到要求都重新讀取](src/mcp_server/server.py)，看得到你在儀表板做的修改。

## 在自己的電腦執行

你需要 Python 3.10 以上、[Node.js](https://nodejs.org) 和 PM2。以下指令適用於 macOS 或 Linux。

```bash
npm install -g pm2
git clone --depth 1 https://github.com/ianlkl11234s/dev-orchestrator.git
cd dev-orchestrator
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
cp data/projects.template.json data/projects.json
streamlit run src/dashboard/app.py --server.port 8500
```

打開 http://localhost:8500。

要接上 Claude Code，在 `dev-orchestrator` 資料夾執行：

```bash
claude mcp add dev-orchestrator -s user -- "$PWD/.venv/bin/python" "$PWD/src/mcp_server/server.py"
```

更多內容請看[技術文件](docs/TECHNICAL.md)、[MCP 設定](docs/MCP_SETUP.md)和[故障排除](docs/TROUBLESHOOTING.md)。

## 授權

這個 repo 目前還沒有授權檔案，但 `pyproject.toml` 標示為 MIT。如果想拿程式去使用，請[先詢問](https://github.com/ianlkl11234s/dev-orchestrator/issues)。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
