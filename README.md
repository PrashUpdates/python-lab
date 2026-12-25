<h1 align="center">🐍 py-labs</h1>

<p align="center">
  <strong>A collection of small Python projects and components, all in one place.</strong>
</p>

<p align="center">
  <a href="#-projects"><img src="https://img.shields.io/badge/🚀_Projects-8E75B2?style=for-the-badge" /></a>
  <a href="#%EF%B8%8F-getting-started"><img src="https://img.shields.io/badge/⚙️_Get_Started-4EAA25?style=for-the-badge" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python_3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/📄_License-555555?style=for-the-badge" /></a>
</p>



## 🛠️ Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,git,github,vscode&perline=4" />
  </a>
</p>

| Technology | Purpose |
|---|---|
| <img src="https://skillicons.dev/icons?i=python" width="20" /> **Python** | Core language |
| <img src="https://skillicons.dev/icons?i=git" width="20" /> **Git** | Version control |
| <img src="https://skillicons.dev/icons?i=github" width="20" /> **GitHub** | Code hosting |
| <img src="https://skillicons.dev/icons?i=vscode" width="20" /> **VS Code** | Code editor |



## 📖 About

**py-labs** is my Python playground. Each folder holds one small, self-contained project or component that I built while learning and experimenting.



## 🚀 Projects

| # | Project | Description | API Key | Open |
|---|---|---|---|---|
| 1 | 🤖 Gemini Terminal Chatbot | Terminal chatbot that remembers the conversation | ✅ Gemini | [![Info](https://img.shields.io/badge/Info-8E75B2?style=flat-square)](./gemini-terminal-chatbot/INFO.md) [![Code](https://img.shields.io/badge/Code-3776AB?style=flat-square)](./gemini-terminal-chatbot/chatbot.py) |

> More projects coming soon. ✨



## 📂 Repository Structure

```
py-labs/
├── gemini-terminal-chatbot/
│   ├── chatbot.py
│   └── INFO.md
├── .gitignore
├── LICENSE
└── README.md
```



## 📋 Prerequisites

- [Python 3.9+](https://www.python.org/downloads/) installed
- [Git](https://git-scm.com/downloads) (optional)

Check your Python version:

```bash
python --version
```



## ⚙️ Getting Started

### 1️⃣ Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd py-labs
```

### 2️⃣ Open a project folder

```bash
cd gemini-terminal-chatbot
```

### 3️⃣ Read that project's INFO.md

Each project folder has an `INFO.md` that says whether an API key is needed, plus setup steps, libraries and the run command.



## 🔐 API Keys

Never push API keys to GitHub. Projects that need a key should read it from an environment variable:

```python
import os

api_key = os.getenv("GEMINI_API_KEY")
```



## ➕ Adding a New Project

1. Create a new folder with a clear name, such as `my-new-project`
2. Add your code and an `INFO.md` inside it (mention whether an API key is needed)
3. Add one row to the **Projects** table above
4. Commit and push

```bash
git add .
git commit -m "Add my-new-project"
git push
```
