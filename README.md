# Dev Orchestrator

**Start, stop and watch your local development projects from one place.**

It gives each project a port (the number in an address such as `localhost:3001`) and runs it with [PM2](https://pm2.keymetrics.io/), a tool that keeps programs running. You can use a web dashboard, or ask Claude Code in plain language. The interface is in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/dev-orchestrator/issues)

<img src="assets/logo.svg" alt="Dev Orchestrator logo" width="120">

This is a personal tool that runs only on your own computer.

## What you can do

- **Register projects**: save each project's folder and start command.
- **Get free ports**: from 3001 to 3099 for front ends and 8000 to 8099 for back ends.
- **Control projects**: start, stop or restart one, or all of them.
- **Read logs**: see what each project prints.
- **Ask Claude**: 10 tools are available through MCP (Model Context Protocol, a way for Claude to use local tools).

## Before you use it

- **Registering a project writes a file.** It creates `.env.local` in that project's folder and **replaces any file with that name**. Back yours up first.
- **It runs the commands you save.** Register only commands you trust.
- **It does not find virtual environments.** For a Python project, write the full path to its program in the start command.

## How it works

- **Check a port three ways**: a number can be free on paper but busy on the computer. The app skips reserved ports and ports already assigned, then [tries to connect to see if something is listening](src/core/port_manager.py).
- **Run any start command**: projects start in different ways. The app [passes your command to a shell under PM2](src/core/process_controller.py) and gives it the assigned port as `PORT`.
- **Keep a way back**: one file holds all projects. Before saving a project change, the app [copies the file and keeps the last 10 copies](src/core/project_registry.py).
- **One list for both entrances**: the dashboard and Claude use the same file. The Claude tools [read it again on each request](src/mcp_server/server.py), so they see changes made in the dashboard.

## Run it on your computer

You need Python 3.10 or later, [Node.js](https://nodejs.org) and PM2. The commands below are for macOS or Linux.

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

Open http://localhost:8500.

To connect Claude Code, run this in the `dev-orchestrator` folder:

```bash
claude mcp add dev-orchestrator -s user -- "$PWD/.venv/bin/python" "$PWD/src/mcp_server/server.py"
```

For more, see the [technical guide](docs/TECHNICAL.md), [MCP setup](docs/MCP_SETUP.md) and [troubleshooting](docs/TROUBLESHOOTING.md) (in Chinese).

## License

This repository doesn't have a license file yet, although `pyproject.toml` names MIT. Please [ask first](https://github.com/ianlkl11234s/dev-orchestrator/issues) if you want to reuse the code.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
