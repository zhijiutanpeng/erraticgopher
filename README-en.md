# ErraticGopher

**语言 / Language / 언어:** [简体中文](./README.md) · [English](./README-en.md) · [한국어](./README-ko.md)

**Full-path automation platform for authorized red-team and pentest work** — a desktop / web tool that keeps asset discovery, site mapping, agent workflows, and vulnerability archiving in one place.

Build: **Gh0xE9 (Zongguan Entropy Lab)**.  
For the current version, always check the in-app **About** page and [GitHub Releases](https://github.com/Gh0xE9/ErraticGopher/releases/latest). Do not treat a number in this document or in a screenshot watermark as the supported release.

> **Use only on targets you have written authorization to test.** Unauthorized probing, exploitation, or damage may be illegal. You are responsible for how you use the tool. This repository and the manual cover install, UI, and operational workflow only. They do not include exploit steps, payloads, or unauthorized testing methods.

---

## What it is

ErraticGopher keeps asset discovery, site mapping, agent work, and vulnerability archiving in a single application. Data is isolated by **project**, and modules can jump to each other's results. The UI supports Simplified Chinese, English, and Korean.

This guide is based on a public `_nolic` release package we ran locally, with fullscreen screenshots from that session. **The screenshots were captured in the Simplified Chinese UI.** If a version watermark appears in an image, it only reflects the build at capture time.

Interface-level capabilities:

- **Agent (Army):** give tasks in a project conversation; configure models, roles, permissions, and the execution environment
- **Multi-source asset work:** port/space mapping and web mapping results land in the same project
- **Vulnerability management and library:** review findings / recon reports in the project; maintain a local document and Nuclei template index globally
- **Two run modes:** desktop (Wails WebView) or web (HTTP, default port `8963`)

---

## Install and start

Download the zip for your platform from the **latest** [GitHub Release](https://github.com/Gh0xE9/ErraticGopher/releases/latest). File names usually look like `ErraticGopher-<tag>-<platform>_nolic.zip`, where `<tag>` is whatever the Releases page shows:

| Platform | Typical asset name |
|------|------|
| Linux x86_64 | `ErraticGopher-<tag>-linux-amd64_nolic.zip` |
| macOS Apple Silicon | `ErraticGopher-<tag>-macos-arm64_nolic.zip` |
| Windows x86_64 | `ErraticGopher-<tag>-windows-amd64_nolic.zip` |

Unzip and run. **The current public `_nolic` package does not require a license file and has no login page.** Linux example (replace the file name with the one you downloaded):

```bash
unzip ErraticGopher-<tag>-linux-amd64_nolic.zip
cd <extracted-directory>
chmod +x ErraticGopher

# Recommended: listen on localhost only
EG_WEB_ADDR=127.0.0.1:8963 ./ErraticGopher
```

Then open [http://127.0.0.1:8963/](http://127.0.0.1:8963/) in a browser.

Environment variables:

| Variable | Purpose |
|------|------|
| `EG_WEB_ADDR` | Listen address, e.g. `127.0.0.1:8963`. If unset, the default is `0.0.0.0:8963` (all interfaces) |
| `EG_WEB_TOKEN` | Optional access token. If unset, the server runs in open mode (no login) |

> **Note:** In open mode on all interfaces, **anyone who can reach this port can operate this host**. For local use, set `EG_WEB_ADDR=127.0.0.1:8963`. If you must expose it remotely, set `EG_WEB_TOKEN` and restrict sources with a firewall.
>

The process writes data in its **working directory**, including `global.db` (global settings and the project list), project data, and extracted frontend assets. Always start it from the same directory so you do not lose track of projects.

After start, the footer shows “server mode” (服务端模式) and the current version in the corner. Trust the About page and Releases for the exact version.

---

## How to use it (from zero)

The walkthrough below follows the UI we actually opened. Screenshots are 1920×1200 fullscreen and were taken in Simplified Chinese. The sample project is `local-demo` (id `ab0f72dde6c3`). **No scans, crawls, exploits, or decompilations were started, and no secrets were entered.** A watermark version in a screenshot is not a claim that the docs only apply to that build.

### 1. Home: project list

The home page lists all projects. The left nav is Home, Fingerprint management, Vulnerability library, and Army overview; System settings and About sit at the bottom. The main area is “All projects”, with filters for active / archived projects and a button to create one.

![Home (no projects yet)](./docs/screenshots/01-home.png)

### 2. Create a project

Click “New project” or “Create your first project”, enter a name, and open it. The project appears as a card and under recent projects, and can be filtered as active or archived.

![Home with the local-demo project](./docs/screenshots/29-home-with-project.png)

Inside the project, “Project settings” in the top right can change the name and description, and bind notification groups (create those first under System settings).

![Project settings](./docs/screenshots/43-project-settings-dialog.png)

### 3. Project dashboard and tool matrix

The project sidebar: Dashboard, Agent, Vulnerability management, Web mapping, PAM / cluster control, Cloud suite, Port scan, Space mapping, Data processing, and Mini-program decompile. The dashboard summarizes tasks, findings, assets, messages, and token usage.

![Project dashboard](./docs/screenshots/30-project-dashboard.png)

The tool matrix provides shortcuts into those modules, plus a scan-task list (empty until you launch a task).

![Tool matrix](./docs/screenshots/31-project-tool-matrix.png)

### 4. Configure the system when you need it

The agent needs a model before it can talk. Open **System settings → LLM configuration** and fill in a Base URL and API key for a provider such as DeepSeek, GLM, or Qwen (the screenshots do not contain real keys). You can run a connectivity test before saving.

![LLM configuration](./docs/screenshots/10-settings-llm.png)

The same settings sidebar also covers space-mapping platforms, notifications, global proxy, agent runtime / roles, SSH hosts, MCP, Skills, tools, and appearance / language. Switch the UI to Simplified Chinese, English, or Korean under Appearance & language.

![Appearance and language](./docs/screenshots/27-settings-appearance.png)

### 5. Agent and Army overview

The in-project Agent page is the workbench: sessions on the left, a task canvas in the middle, suggested entry points on the right, and permission / model controls at the bottom.

![Project agent](./docs/screenshots/32-project-agent.png)

The global Army overview summarizes agent counts and status across projects, and can jump into a project to start a task.

![Army overview](./docs/screenshots/02-agents.png)

### 6. Asset and mapping pages

Use these pages only inside a **written authorization scope**. This guide explains how to open and read the UI; it does not give scan or exploit steps.

- **Port scan:** enter authorized IPs, domains, or ranges, choose a port preset and detection options, and review the table below.
- **Space mapping:** write a query for a platform such as FOFA; configure that platform's API key under System settings first.
- **Web mapping:** create mapping tasks against authorized sites; results show title, URL, status, and related columns.
- **Vulnerability management:** “Findings” and “Recon reports” views, filterable by severity.

![Port scan](./docs/screenshots/36-project-portscan.png)

![Web mapping](./docs/screenshots/35-project-webcrawl.png)

![Vulnerability management](./docs/screenshots/33-project-vuln-reports.png)

### 7. Other project modules

- **PAM / cluster control and Cloud suite:** entry points for assessing authorized privileged systems and cloud accounts you already own. Do not paste credentials that are not yours. This guide does not describe any exploitation method.
- **Data processing:** tabs include CyberChef, HackTools, data processing, and credential generation. The data-processing tab helps sort, deduplicate, and extract domains or IPs from text. The CyberChef tab did not finish rendering in our walkthrough, so there is no screenshot of it.
- **Decompile:** inspect QQ / WeChat mini-program packages already cached on this machine; confirm the cache path in Mini-program settings.

![Data processing](./docs/screenshots/40-project-dataprocess.png)

![Mini-program decompile](./docs/screenshots/41-project-wxdecompile-qq.png)

### 8. Fingerprints, vulnerability library, and About

Global Fingerprint management browses the built-in Web / CMS fingerprint set (the count in the screenshot is only the library size at capture time) and lets you maintain custom fingerprints or run a match test.

![Fingerprint management](./docs/screenshots/03-fingerprint-custom.png)

The Vulnerability library indexes local documents and Nuclei templates. Set paths under Path settings; nothing is indexed until you do.

![Vulnerability library](./docs/screenshots/06-vulnmanager.png)

The About page shows the product name, the **current** version, the Gh0xE9 (Zongguan Entropy Lab) build line, and the safety disclaimer. Trust that page and GitHub Releases for the version.

![About](./docs/screenshots/28-about.png)

---

## Suggested workflow

Inside a written authorization window, a natural path through the UI is:

```text
Start (prefer EG_WEB_ADDR=127.0.0.1:8963)
  → Create a project
  → Configure LLM / mapping platforms / notifications as needed
  → Run port scan or space mapping to bring assets into the project
  → Map authorized sites
  → Use the agent to help analyze (check the permission level first)
  → Review findings and reports in Vulnerability management
```

Only operate on authorized targets. Do not launch tasks against unauthorized public assets, example hostnames in screenshots, or anyone else's environment.

The companion **ErraticGopher_Website** repository has the full product showcase and user manual, including the complete set of fullscreen screenshots.

---

## Disclaimer

ErraticGopher is an integrated tool for **authorized** security testing and red-team exercises. Before use, you must have written authorization from the owner of the target system or network, and you must follow applicable law.

Unauthorized probing, scanning, exploitation, or damage of any system, network, or data may be illegal. Legal responsibility rests with the user.

The software is provided “as is”. The authors are not liable for any direct or indirect loss, data leak, business interruption, or legal dispute caused by misuse, abuse, or unauthorized use. Downloading, installing, or using the tool means you have read, understood, and agreed to these terms.

<p align="center"><sub>Copyright © Gh0xE9 · ErraticGopher · Use only on targets with written authorization</sub></p>
