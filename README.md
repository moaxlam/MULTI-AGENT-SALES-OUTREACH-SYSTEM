# Multi-Agent Sales Outreach System

An end-to-end multi-agent AI system that drafts, evaluates, selects, and dispatches cold sales emails for **Qalam AI** (an AI Agency providing AI-based solutions to businesses). Powered by OpenRouter (`poolside/laguna-s-2.1`), custom function calling, and automated email delivery using the **Resend API**.

---

## 📌 Project Overview

This project demonstrates a **Manager-Worker (Orchestrator)** agent pattern:
1. **Sales Manager (Orchestrator)** receives a high-level task: *"Generate three cold sales emails using different personas, pick the best one, and send it."*
2. The Manager invokes **3 specialized sub-agent tools** in parallel/sequence:
   - **Professional Sales Agent**: Writes serious, high-gravitas, credible emails.
   - **Humorous Sales Agent**: Writes witty, engaging, conversational emails.
   - **Executive Sales Agent**: Writes concise, direct, senior-executive style emails.
3. The Manager collects all 3 drafts, evaluates them against business criteria, selects the winning email, and executes the **`send_email_tool`**.
4. The winning email is delivered to the prospect via the **Resend API**.

---

## 📸 Screenshots & Proof of Execution

### 1. Multi-Agent Orchestration & Execution Log
Below is the live execution output showing the Sales Manager orchestrator calling all 3 email writer tools, evaluating the responses, and triggering `send_email_tool`:

![Multi-Agent Tool Execution Output](assets/execution_output.jpg)

---

### 2. Resend API Delivery Dashboard
Below is the Resend Dashboard showing successful email deliveries, recipient engagement (Opened/Delivered), and delivery timestamps:

![Resend Email Delivery Dashboard](assets/resend_dashboard.jpg)

---

## 🏗️ Architecture & Workflow

```mermaid
flowchart TD
    Task[Task Prompt: Generate & Send Email] --> Manager[Sales Manager Orchestrator]
    
    subgraph SubAgentTools [Sales Email Writer Tools]
        Writer1[sales_email_writer_1\nProfessional Agent]
        Writer2[sales_email_writer_2\nHumorous Agent]
        Writer3[sales_email_writer_3\nExecutive Agent]
    end

    Manager -->|Tool Call 1| Writer1
    Manager -->|Tool Call 2| Writer2
    Manager -->|Tool Call 3| Writer3
    
    Writer1 -->|Draft 1: Serious & Credible| Manager
    Writer2 -->|Draft 2: Witty & Humorous| Manager
    Writer3 -->|Draft 3: Concise Executive| Manager
    
    Manager -->|Evaluate & Compare 3 Drafts| Selection{Select Winning Draft}
    Selection -->|Invoke Tool| EmailTool[send_email_tool]
    EmailTool -->|Deliver Email| ResendAPI[Resend API\nresend.Emails.send]
    ResendAPI --> Recipient[Recipient Inbox]
```

---

## 📓 Complete Cell-by-Cell Notebook Analysis

`lab2_test.ipynb` consists of 19 code cells organized into logical modules:

| Cell Range | Module | Description |
| :--- | :--- | :--- |
| **Cells 1–3** | **Setup & Environment** | Imports core modules (`asyncio`, `json`, `requests`, `resend`, `dotenv`). Loads `.env` variables (`OPENROUTER_API_KEY`, `RESEND_API_KEY`, `RECIPIENT_EMAIL`). Configures model target (`poolside/laguna-s-2.1`) and OpenRouter endpoint URL. |
| **Cell 4** | **Email Transport Function** | Defines `send_message(subject, text_body, html_body)` leveraging the `resend` Python SDK (`resend.Emails.send()`). |
| **Cell 5** | **Sub-Agent Definitions** | Configures prompt instructions and models for the 3 sales writer agents (`sales_agent1`, `sales_agent2`, `sales_agent3`). |
| **Cells 6–9** | **Writer Tool Schemas** | Defines OpenAI-compatible function calling schemas (`tool1`, `tool2`, `tool3`) for each sales email writer tool. |
| **Cells 10–11** | **Email Tool & Schema** | Defines `send_email_tool()` Python function and its function calling JSON schema (`send_email_tool_schema`). |
| **Cell 12** | **Async Tool Handlers** | Defines `sales_email_writer_1`, `sales_email_writer_2`, and `sales_email_writer_3` async functions that launch nested agent runs via `run_agent()`. |
| **Cells 13–14** | **Tool Registry** | Maps tool function names to Python function objects in `tool_functions` dictionary and builds the master `tools` list. |
| **Cells 15–16** | **Orchestrator Agent** | Configures the **Sales Manager** agent with instructions enforcing a strict 7-step evaluation and single-send protocol. |
| **Cell 17** | **Agent Execution Engine** | Implements the async `run_agent(agent, message)` loop handling OpenRouter API POST calls, dynamic tool execution, reasoning field sanitization, multi-turn tool loops, and response extraction. |
| **Cell 18** | **Execution & Result** | Executes the main orchestration task via `await run_agent(sales_manager, task)` and prints status updates and the final confirmation. |
| **Cell 19** | **Config Verification** | Validates recipient environment variables and `RESEND_API_KEY` configuration. |

---

## 🔑 Environment Setup (`.env`)

Ensure your root `.env` file (`agents/.env`) contains the following configuration:

```env
# OpenRouter API Key (Required for LLM orchestration & writers)
OPENROUTER_API_KEY=your_openrouter_api_key

# Resend API Configuration
RESEND_API_KEY=your_resend_api_key
RECIPIENT_EMAIL=recipient_email@example.com
```

> 💡 **Resend Setup**: Obtain your API key from the [Resend Dashboard](https://resend.com/api-keys). The `resend` Python package authenticates using `RESEND_API_KEY` to send emails.

---

## ⚙️ Key Technical Highlights

### 1. Resend API Email Delivery
- Email delivery is powered exclusively by the `resend` Python SDK (`resend.Emails.send()`).
- Authenticated seamlessly using `RESEND_API_KEY`.

### 2. Custom Multi-Turn Agent Loop (`run_agent`)
- Directly communicates with OpenRouter's `/chat/completions` endpoint.
- Handles tool calls (`tool_calls`) returned by the LLM.
- Safely formats assistant and tool messages (stripping non-standard fields like `reasoning_content` to prevent API errors).
- Recursively supports nested agent tool execution (`Sales Manager` -> `Sub-Agent Writer` -> `OpenRouter`).

### 3. Guardrails & Single-Email Protocol
The Sales Manager's prompt explicitly restricts execution so that:
- All 3 sub-agent tools must be called first.
- The manager evaluates all 3 outputs before taking action.
- Only **ONE** final email is dispatched via `send_email_tool`.

---

## 🚀 Running the Notebook

1. **Activate Virtual Environment**:
   ```bash
   uv sync
   ```
2. **Open Notebook**:
   Open `lab2_test.ipynb` in VS Code or Jupyter Notebook.
3. **Select Kernel**:
   Choose `.venv` (`Python 3.12+`).
4. **Run Cells**:
   Execute cells 1 through 19 sequentially.
