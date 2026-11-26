# 🤖 ADK Email Agent — Build Your Own AI Employee

> **AI DataYard x COMSATS Webinar** — Build an AI agent that reads your emails, checks your calendar, and drafts meeting replies — all with human approval before any action is taken.

---

## 📌 What This Project Does

This project uses **Google ADK (Agent Development Kit)** + **Gemini** to build an AI Email Agent that:

1. **Reads** your inbox and finds meeting requests
2. **Extracts** meeting details (date, time, topic, sender)
3. **Checks** your calendar for availability
4. **Drafts** a professional reply — and waits for your approval before sending

> ⚠️ The agent **never sends emails automatically**. Human approval is always required.

---

## 🧠 Concepts Covered

- What is an AI Agent (vs regular AI)?
- The Agent Loop — Plan → Tool → Result → Decide
- Writing tools as plain Python functions
- Human-in-the-Loop design
- Prompt Injection attacks and how to defend against them

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Google ADK](https://google.github.io/adk-docs/) | Agent framework |
| [Gemini 1.5 Flash Lite](https://aistudio.google.com) | LLM (free via AI Studio) |
| Python 3.10+ | Language |
| Jupyter Notebook | Interactive demo |

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/adk-email-agent.git
cd adk-email-agent
```

### 2. Install dependencies

```bash
pip install google-adk
```

### 3. Set your API key

Get a free API key from [Google AI Studio](https://aistudio.google.com).

```bash
export GOOGLE_API_KEY="your_api_key_here"
```

On Windows (PowerShell):

```powershell
$env:GOOGLE_API_KEY = "your_api_key_here"
```

### 4. Open the notebook

```bash
jupyter notebook AI_Employee_Email_Agent_Webinar.ipynb
```

Run the cells top to bottom and follow the instructions inside.

---

## 📂 Project Structure

```
adk-email-agent/
├── AI_Employee_Email_Agent_Webinar.ipynb   # Main notebook (start here)
└── README.md
```

---

## 🔧 The 4 Agent Tools

```python
read_emails()               # Step 1 — read inbox
extract_meeting_details()   # Step 2 — parse meeting request
check_calendar()            # Step 3 — check availability
draft_reply()               # Step 4 — write reply (needs approval)
```

Each tool is a plain Python function. The agent decides when to call them based on the docstring.

---

## 🔐 Security: Human-in-the-Loop

The agent is designed with safety first:

- `draft_reply()` always sets `requires_human_approval: True`
- The agent **never** sends emails or creates calendar events automatically
- A prompt injection demo shows how hidden instructions in emails can try to hijack the agent — and how to defend against it

---

## 🎓 Learn More

| Resource | Link |
|----------|------|
| Google ADK Docs | [google.github.io/adk-docs](https://google.github.io/adk-docs/) |
| Google AI Studio (free API) | [aistudio.google.com](https://aistudio.google.com) |
| AI DataYard Generative AI Bootcamp | [AI DataYard](https://aidatayard.com) |
| DeepLearning.ai (free courses) | [deeplearning.ai](https://deeplearning.ai) |

---

## 👨‍💻 About the Author

**Ehtesham Raza**  
AI Product Manager @ DataTechcon | Trainer @ AI DataYard  

Built for the **AI DataYard x COMSATS** online webinar — *Build Your Own AI Employee*.

---

## 📄 License

MIT License — free to use, share, and modify.
