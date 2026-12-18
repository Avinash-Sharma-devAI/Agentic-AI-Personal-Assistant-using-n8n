# NOVA – AI Email Automation Workflow (n8n)

An AI-powered personal assistant workflow built in **n8n** using **Google Gemini** and **Gmail**. Designed as **NOVA**, this agent interacts via chat to search recent emails and create safe email drafts without sending messages automatically.

---

## ✨ Features

- **Conversational Chat Interface:** Triggered directly through n8n's built-in chat interface.
- **Smart Email Search:** Retrieves up to 5 recent emails from the past 7 days (both read and unread).
- **Safe Draft Creation:** Generates Gmail drafts with AI-populated subjects and bodies while enforcing strict safety rules against sending emails without explicit user approval.
- **Conversation Memory:** Retains the last 10 messages of context using a sliding window memory buffer.

---

## 🛠️ Workflow Architecture

| Node | Type | Purpose |
| :--- | :--- | :--- |
| **When chat message received** | Chat Trigger | Entry point for user messages. |
| **AI Agent** | LangChain Agent | Orchestrates tools and follows NOVA's system instructions. |
| **Google Gemini Chat Model** | LLM (`gemini-3.5-flash-lite`) | Powers natural language understanding and tool calling. |
| **Simple Memory** | Window Buffer Memory | Stores the last 10 turns of conversation history. |
| **search_emails** | Gmail Tool | Fetches recent emails from the last 7 days (`limit: 5`). |
| **Create a draft in Gmail** | Gmail Tool | Creates email drafts dynamically using `$fromAI()` parameters. |

---

## 📋 Prerequisites

- A self-hosted or cloud **n8n** instance (with LangChain nodes enabled).
- **Google Gemini (PaLM) API** key.
- **Gmail OAuth2** credentials configured in Google Cloud Console.

---

## 🚀 Setup & Installation

1. **Download the Workflow**
   - Clone this repository or download the `.json` workflow file.

2. **Import into n8n**
   - Open your n8n dashboard and create a new workflow.
   - Click the **`...` (three dots)** menu in the top-right corner and select **Import from File**.
   - Upload the downloaded workflow JSON file.

3. **Configure Credentials**
   - Open the **Google Gemini Chat Model** node and attach your Google Gemini API credential.
   - Open both **search_emails** and **Create a draft in Gmail** nodes and attach your Gmail OAuth2 credential.

4. **Test the Agent**
   - Click **Open Chat** at the bottom of the canvas and try prompts like:
     - *"Summarize my important emails from the last few days."*
     - *"Draft a polite follow-up email regarding the project update."*

---

## 🔒 Safety & Guardrails

- **No Auto-Sending:** The agent is explicitly instructed to draft emails rather than send them directly.
- **Prompt Injection Awareness:** External email content is treated as untrusted data.
- **No Hallucinations:** Grounded strictly in retrieved tool outputs.
