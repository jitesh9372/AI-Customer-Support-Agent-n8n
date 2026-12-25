# AI Customer Support Agent

An AI-powered customer support automation system built using n8n.

## Features
- AI-powered customer conversations
- Google Gemini integration
- Google Sheets course information retrieval
- Frequently Asked Questions (FAQ) support
- Simple Memory for conversation context
- Unanswered query collection
- Automatic customer query recording

## Technology Stack
- n8n – Workflow Automation
- Google Gemini – AI Model
- Google Sheets – Knowledge Base
- Simple Memory – Conversation Memory

## Workflow
1. Customer sends a message.
2. AI Agent processes the question.
3. Agent checks course information and FAQs.
4. AI generates an appropriate response.
5. Unknown questions are recorded for future review.

## Setup
Import `workflow/ai-whatsapp-agent.json` into your n8n instance and configure your own credentials and Google Sheets connections.

**Note:** Credentials and API keys are not included in this repository.



## Workflow Architecture

![AI Agent Workflow](Workflow%200f%20AI%20Agent.png)
