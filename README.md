<h1 align="center">🐍 py-labs</h1>

<p align="center">
  <strong>A collection of small Python projects and components, all in one place.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Projects-Growing-8E75B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Learning-By%20Building-4EAA25?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Maintained%3F-Yes-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/PRs-Welcome-blue?style=flat-square" />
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

| # | Project | Description | Tech |
|---|---|---|---|
| 1 | 🤖 [Gemini Terminal Chatbot](./gemini-terminal-chatbot) | Command-line chatbot that remembers the conversation | Python, Google Gemini API |

> More projects coming soon. ✨



## 📂 Repository Structure

```
py-labs/
├── gemini-terminal-chatbot/
│   ├── chatbot.py
│   └── README.md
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

### 3️⃣ Follow that project's README

Each project has its own setup steps, libraries and run command.



## 🔐 API Keys

Never push API keys to GitHub. Projects that need a key should read it from an environment variable:

```python
import os

api_key = os.getenv("GEMINI_API_KEY")
```



## ➕ Adding a New Project

1. Create a new folder with a clear name, such as `my-new-project`
2. Add your code and a `README.md` inside it
3. Add one row to the **Projects** table above
4. Commit and push

```bash
git add .
git commit -m "Add my-new-project"
git push
```
