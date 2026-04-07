\# 🤖 AI Insurance Support Agent (Telegram \& n8n)



An intelligent customer support chatbot built for "Kommesk" Insurance Company. This project demonstrates an automated AI pipeline that handles client inquiries, filters non-relevant questions, and provides accurate consultations based on official insurance policies.



\## 🚀 Key Features

\* \*\*Smart Routing:\*\* Uses Regex and logical switch nodes to detect greetings, categorize user intents, and route them to the appropriate processing branch.

\* \*\*AI-Powered Responses:\*\* Integrated with \*\*OpenAI (GPT-4o/GPT-3.5)\*\* to generate polite, context-aware, and highly accurate answers regarding insurance tariffs.

\* \*\*Topic Restriction (Guardrails):\*\* The AI is strictly prompted to decline answering questions unrelated to Kommesk insurance products.

\* \*\*Seamless Telegram Integration:\*\* Real-time updates and "typing" chat actions to provide a smooth user experience.



\## 🛠 Tech Stack \& Tools

\* \*\*Workflow Automation:\*\* n8n (Node-based workflow execution)

\* \*\*AI Model:\*\* OpenAI API

\* \*\*Platform:\*\* Telegram Bot API

\* \*\*Development \& Version Control:\*\* \*\*GitHub\*\* (used for workflow versioning, documentation, and maintaining Infrastructure as Code). \*GitHub Copilot was also utilized to optimize Regex patterns and system prompts.\*



\## ⚙️ How to use this repository

This repository contains the exported logic of the AI agent as a JSON file.



1\. Clone the repository via GitHub:

&#x20;  \\`\\`\\`bash

&#x20;  git clone https://github.com/YOUR\_USERNAME/insurance-ai-bot.git

&#x20;  \\`\\`\\`

2\. Open your \[n8n](https://n8n.io/) instance.

3\. Create a new workflow.

4\. Click on the three dots in the top right corner and select \*\*Import from File\*\*.

5\. Upload the `telebot.json` file.

6\. Re-authenticate the Telegram Trigger and OpenAI nodes with your own API credentials.

