# 🤖 AI Customer Support Agent with Human Handoff (n8n)

An intelligent, production-ready **AI Customer Support Workflow** built with **n8n** and **Google Gemini**. This agent automatically resolves routine customer inquiries using contextual memory and seamlessly escalates complex, frustrated, or sensitive cases to a human specialist.

![Workflow Architecture](workflow-preview.png)

## ✨ Key Features
- **Real-Time Chat Trigger:** Captures incoming customer messages along with unique session IDs.
- **Intent & Sentiment Analysis:** Powered by **Google Gemini**, the agent detects user frustration, refund requests, or explicit requests for human assistance.
- **Contextual Memory:** Uses **Simple Memory** to remember ongoing conversation history per session so users never repeat themselves.
- **Smart Human Escalation (`handoff_to_human`):** Automatically triggers a custom handoff tool to log a priority ticket and notify human support when AI resolution isn't appropriate.

## 🛠️ Tech Stack
- **Workflow Automation:** n8n
- **LLM / AI Brain:** Google Gemini Chat Model
- **Memory Management:** n8n Window Buffer / Simple Memory
- **Custom Escalation Logic:** JavaScript Code Tool (`handoff_to_human`)

## 🚀 How to Import & Use
1. Download the `ai-support-human-handoff.json` file from this repository.
2. Open your **n8n** dashboard and create a new workflow.
3. Click the **`...` (Menu)** icon at the top left $\rightarrow$ **Import from File** $\rightarrow$ select the downloaded JSON file.
4. Connect your **Google Gemini API** credentials to the Chat Model node.
5. Click **Publish** and test using the built-in Chat window!
