<h1 align="center">🤖 Gemini Terminal Chatbot</h1>

<p align="center"><strong>A simple terminal chatbot powered by Google Gemini.</strong></p>

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/Back-python--lab-64748B?style=flat&labelColor=0d1117&logo=github&logoColor=white" alt="Back to python-lab" height="28" /></a>
  <a href="./chatbot.py"><img src="https://img.shields.io/badge/Code-chatbot.py-3B82F6?style=flat&labelColor=0d1117&logo=python&logoColor=white" alt="View code" height="28" /></a>
  <a href="https://aistudio.google.com/api-keys"><img src="https://img.shields.io/badge/API_Key-Get-8B5CF6?style=flat&labelColor=0d1117&logo=googlegemini&logoColor=white" alt="Get API key" height="28" /></a>
</p>

---

## 📌 Project Info

| Detail | Value |
|---|---|
| **API key required?** | ✅ Yes, Google Gemini (free tier available) |
| **Internet required?** | ✅ Yes |
| **Python** | 3.9+ |
| **Library** | `google-genai` |
| **Main file** | `chatbot.py` |
| **Interface** | Terminal |

## ✨ Features

- 💬 Remembers previous messages in the session
- ⚡ Uses a Gemini Flash model
- 🛡️ Handles server, API and unexpected errors
- 🚪 Type `exit` or press `Ctrl + C` to quit

## ⚙️ Setup

**1. Install the library**

```bash
pip install google-genai
```

**2. Get an API key** from [Google AI Studio](https://aistudio.google.com/api-keys).

**3. Set it as an environment variable**

Windows (CMD), then reopen the terminal:

```bash
setx GEMINI_API_KEY "your_api_key_here"
```

Mac / Linux / Termux:

```bash
export GEMINI_API_KEY="your_api_key_here"
```

**4. Use it in `chatbot.py`**

```python
import os

client = genai.Client(
    api_key=os.getenv("GEMINI_API_KEY")
)
```

**5. Run**

```bash
python chatbot.py
```

## 🧯 Common Errors

| Error | Fix |
|---|---|
| `ServerError` | Server is busy, try again later |
| `ClientError` | Check your API key and model name |
| `ModuleNotFoundError` | Run `pip install google-genai` |
| Rate limit / quota | Wait and try again |
