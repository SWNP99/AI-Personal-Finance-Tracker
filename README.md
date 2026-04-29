# 💰 Money Tracker — AI Personal Finance Tracker

An AI-powered personal finance assistant. Chat naturally to log your salary and expenses, check your balance, and get a monthly spending breakdown — no forms, no spreadsheets.

---

## Features

- Set your monthly salary via natural language
- Log expenses by just describing what you spent
- Check remaining balance anytime
- Get a category-wise spending breakdown with a bar chart
- All data stored locally in SQLite

---

## Tech Stack

- **LLM** — OpenAI / Groq / Ollama (any OpenAI-compatible API)
- **UI** — Gradio
- **Database** — SQLite3
- **Tool Calling** — OpenAI function calling format

---

## Setup

### 1. Install dependencies

```bash
uv add -r requirements.txt
```

### 2. Add your API key

Create a `.env` file:

```env
OPENAI_API_KEY=your-key-here

```

---

## How It Works

```
User message
     │
     ▼
LLM decides which tool to call
     │
     ├── set_salary()          → saves income to DB
     ├── log_expenses()        → records expense, returns balance
     ├── get_balance()         → salary minus total spent
     └── get_expense_summary() → category breakdown
     │
     ▼
Result → LLM composes reply → Gradio displays it
```

---

## Example Conversations

| You say | What happens |
|---|---|
| `My salary is $3,000` | Saves salary for current month |
| `Paid rent $900` | Logs under Rent, shows remaining |
| `How much is left?` | Returns current balance |
| `Show spending breakdown` | Category summary + bar chart |


## Screenshots

![Screenshot 1](https://raw.githubusercontent.com/SWNP99/AI-Personal-Finance-Tracker/main/screenshots/1.png)
![Screenshot 1](https://raw.githubusercontent.com/SWNP99/AI-Personal-Finance-Tracker/main/screenshots/2.png)
![Screenshot 1](https://raw.githubusercontent.com/SWNP99/AI-Personal-Finance-Tracker/main/screenshots/3.png)
![Screenshot 1](https://raw.githubusercontent.com/SWNP99/AI-Personal-Finance-Tracker/main/screenshots/4.png)
![Screenshot 1](https://raw.githubusercontent.com/SWNP99/AI-Personal-Finance-Tracker/main/screenshots/5.png)



