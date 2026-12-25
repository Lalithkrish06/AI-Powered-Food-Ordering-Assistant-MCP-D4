# 🍕 ZomatoBite AI — AI-Powered Food Ordering Assistant Using MCP

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2004-6366F1?style=for-the-badge" alt="Day 04">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Protocol-MCP-8B5CF6?style=for-the-badge" alt="MCP">
  <img src="https://img.shields.io/badge/Integration-Zomato-E23744?style=for-the-badge" alt="Zomato">
  <img src="https://img.shields.io/badge/LLM-DeepSeek-4D6BFE?style=for-the-badge" alt="DeepSeek">
  <img src="https://img.shields.io/badge/Auth-OAuth%202.0-3B82F6?style=for-the-badge" alt="OAuth 2.0">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Discover Food. Choose Your Meal. Order Smarter.</b>
</p>

---

## 📌 Project Introduction

**ZomatoBite AI** is an intelligent food ordering assistant built with **n8n**, **DeepSeek**, and the **Model Context Protocol (MCP)**.

It connects an AI Agent to the **Zomato MCP server**, so users can explore food options and manage ordering requests through natural-language conversation instead of navigating multiple screens.

A confirmation-based instruction asks the assistant to present the restaurant, selected items, delivery address, and total before proceeding with an order.

The workflow combines five components:

- 💬 **MCP Chat** as the conversational interface
- 🧠 An **AI Agent** that coordinates requests and tools
- ✨ **DeepSeek** as the language model
- 🗂️ **Simple Memory** for conversational context
- 🍽️ **Zomato MCP** for food-service tools

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | ZomatoBite AI |
| ⚙️ **Platform** | n8n |
| 💬 **Language Model** | DeepSeek |
| 🔌 **Protocol** | Model Context Protocol (MCP) |
| 🍽️ **Integration** | Zomato MCP Server |
| 🔐 **Authentication** | MCP OAuth 2.0 |
| 🧠 **Architecture** | AI Agent with Memory and MCP Tools |
| 📅 **Training Stage** | Four-Day Agentic AI & n8n Training |

> ⚠️ **Safety note:** The order confirmation is an **instruction to the AI Agent**, not a guaranteed transaction safeguard. See [Security and Order Confirmation](#-security-and-order-confirmation).

---

## 🎯 Problem Definition

Food ordering platforms offer many restaurants, menus, and options, but users still move through several interfaces to discover food and complete an order.

ZomatoBite AI explores how conversational AI and MCP can simplify that interaction.

> **Core problem:** How can an AI assistant use a food platform's capabilities through a standard protocol, while keeping the user in control of the final order?
>
> **Proposed approach:** Connect an n8n AI Agent to the Zomato MCP server and instruct it to show a full order summary and wait for confirmation before ordering.

---

## 💡 Project Goals

1. Integrate Zomato with an AI Agent using MCP
2. Enable natural-language food ordering interactions
3. Explore AI-powered restaurant and food discovery
4. Connect external food-service tools to n8n
5. Maintain conversational context
6. Introduce user confirmation before order placement
7. Demonstrate practical MCP-based automation

---

## 🧩 System Capabilities

| Capability | Implementation |
|---|---|
| 💬 Conversational interaction | MCP Chat (n8n Chat Trigger) |
| ✨ AI response generation | DeepSeek Chat Model |
| 🧠 Task orchestration | n8n AI Agent |
| 🗂️ Context management | Simple Memory |
| 🍽️ Food-service tools | Zomato MCP |
| ✅ Order confirmation | AI Agent system instruction |

> ⚠️ **Current scope:** Actual capabilities depend on the tools exposed by the Zomato MCP server and the permissions granted to the connected account.

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">
  <img width="1738" height="567" alt="image" src="https://github.com/user-attachments/assets/185df507-9dd7-4e93-9b2d-f60985759d89" />

</div>

<br>


---

## 🏗️ System Architecture

The AI Agent sits at the center. The model, memory, and Zomato MCP client connect to it as AI connections. The diagram also shows the intended confirmation flow before an order is placed.

```mermaid
flowchart TD
    U["User"]
    C["MCP Chat"]
    A["AI Agent"]
    M["DeepSeek Chat Model"]
    MEM["Simple Memory"]
    Z["Zomato MCP Client"]
    S["Order Summary"]
    D{"User Confirmation"}
    P["Order Placement via MCP"]
    X["Modify or Cancel"]
    R["Order Result"]

    U --> C
    C --> A
    M -.->|Language Model| A
    MEM -.->|Conversation Context| A
    Z -.->|Food Ordering Tools| A
    A --> S
    S --> D
    D -->|Confirmed| P
    D -->|Not Confirmed| X
    P --> R
    R --> U

    classDef user fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef agent fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef model fill:#2563EB,stroke:#1e40af,color:#ffffff
    classDef memory fill:#047857,stroke:#065f46,color:#ffffff
    classDef tool fill:#B45309,stroke:#78350f,color:#ffffff
    classDef decision fill:#BE123C,stroke:#881337,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class U,C user
    class A agent
    class M model
    class MEM memory
    class Z,P tool
    class D,X decision
    class S,R output
```

> Dotted lines are AI-specific connections (language model, memory, tools). The diagram shows the **intended** confirmation flow. Actual order operations depend on the tools exposed by the Zomato MCP server.

### Architecture Layers

| Layer | Responsibility |
|---|---|
| 💬 **Interaction** | MCP Chat receives user messages and displays responses |
| 🧠 **Intelligence** | The AI Agent interprets requests and decides when tools are needed |
| ✨ **Language** | DeepSeek provides language understanding and response generation |
| 🗂️ **Context** | Simple Memory keeps a window of recent conversation |
| 🍽️ **Integration** | Zomato MCP exposes food-service tools to the agent |

---

## ⚙️ Detailed Workflow Implementation

### 1️⃣ MCP Chat — Chat Trigger

**Category:** User Interaction

**Purpose:** The entry point of the workflow. It provides the conversational interface.

**Responsibilities:**

- Accept user messages
- Start the n8n workflow
- Pass requests to the AI Agent
- Display assistant responses

**Execution:**

1. The user opens the chat interface.
2. The user submits a food-related request.
3. The Chat Trigger receives the message.
4. The message is passed to the AI Agent.

---

### 2️⃣ AI Agent

**Category:** Intelligence and Orchestration

**Purpose:** The central component. It coordinates the language model, memory, and Zomato MCP tools to handle user requests.

**Responsibilities:**

- Understand food-related requests
- Coordinate available Zomato MCP tools
- Process restaurant and ordering information
- Use conversational memory
- Generate responses
- Follow the configured order-confirmation instruction

**Configured system instruction:**

Before placing an order, the assistant must display:

| Required Detail | Description |
|---|---|
| 🏪 Restaurant name | Where the order is placed |
| 🍽️ Selected food items | What is being ordered |
| 📍 Delivery address | Where it will be delivered |
| 💰 Total order amount | The final amount |

It must then wait for user confirmation before placing the order.

**Execution:**

1. Receives the request from MCP Chat.
2. Sends it to DeepSeek for language processing.
3. Loads recent context from Simple Memory.
4. Calls Zomato MCP tools when needed.
5. Presents restaurant and food information.
6. Shows the order summary and waits for confirmation.
7. Proceeds through an available ordering tool only if confirmed.

---

### 3️⃣ DeepSeek Chat Model

**Category:** Language Model Integration

**Purpose:** Provides natural-language understanding and response generation.

**Responsibilities:**

- Understand user requests
- Interpret food preferences
- Support tool selection
- Generate conversational responses

**Execution:**

1. The AI Agent sends a language-processing request.
2. DeepSeek interprets the request and the available tools.
3. DeepSeek generates the output, including tool-use decisions.
4. The output is returned to the AI Agent.

---

### 4️⃣ Simple Memory

**Category:** Context Management

**Purpose:** Keeps a window of recent conversation so the assistant understands follow-up requests.

| Message | Example |
|---|---|
| **First** | "Find popular biryani options." |
| **Follow-up** | "Add two of the first one to my order." |

Memory helps the assistant understand that the second request refers to the result of the first.

**Responsibilities:**

- Retain recent conversation information
- Help understand follow-up requests
- Support continuous ordering conversations

> ⚠️ **Technical limitation:** Simple Memory is not permanent order history or a database.

---

### 5️⃣ Zomato MCP

**Category:** External MCP Integration

**Purpose:** Connects the AI Agent to the external Zomato MCP server.

**Configuration:**

| Parameter | Configuration |
|---|---|
| Endpoint | `https://mcp-server.zomato.com/mcp` |
| Authentication | MCP OAuth 2.0 |
| Connection | AI Agent |
| Connection Type | Tool |

**Responsibilities:**

- Connect to the Zomato MCP service
- Expose available food-service tools
- Enable supported restaurant and ordering interactions
- Return tool results to the AI Agent

**Execution:**

1. The AI Agent decides a tool is needed.
2. The agent calls a Zomato tool through the MCP client.
3. The Zomato server processes it under the connected account's permissions.
4. The result is returned to the AI Agent.
5. The agent uses it to prepare its answer.

> ⚠️ Actual capabilities depend on the tools exposed by the connected Zomato MCP server and the permissions granted.

---

## 🔄 Complete Execution Lifecycle

| Stage | Component | Operation |
|---|---|---|
| 01 | MCP Chat | Receives the user's food request |
| 02 | AI Agent | Takes over and starts processing |
| 03 | Simple Memory | Supplies recent conversation context |
| 04 | DeepSeek | Interprets the request and decides on tool use |
| 05 | Zomato MCP | Runs discovery or menu tools when invoked |
| 06 | AI Agent | Presents restaurant and food information |
| 07 | AI Agent | Shows the order summary and waits for confirmation |
| 08 | Zomato MCP | Places the order only if the user confirmed |
| 09 | MCP Chat | Displays the result to the user |

### 💬 Example Interaction

**User request:**

```text
Find popular biryani options and add two to my order.
```

**Expected workflow behaviour:**

1. MCP Chat receives the request.
2. The AI Agent passes it to DeepSeek with the conversation context.
3. The agent calls Zomato MCP tools to find options.
4. The assistant presents the options and the selected items.
5. Before ordering, it shows the restaurant, items, delivery address, and total.
6. It waits for the user to confirm.
7. Only after confirmation does it use an available ordering tool.

> The exact behaviour depends on the model output, the enabled MCP tools, and the account permissions.

### ❓ Example User Queries

| Category | Example Question |
|---|---|
| 🥗 Food Discovery | Find restaurants serving vegetarian food. |
| 📍 Restaurant Search | Show available restaurants near my location. |
| 🍛 Food Selection | Find popular biryani options. |
| 📋 Menu Information | Show the available items at a restaurant. |
| 🛒 Order Preparation | Add two pizzas to my order. |
| 🧾 Order Summary | Show my selected items and total amount. |
| ✅ Order Confirmation | I confirm this order. |
| 🔧 Order Management | Show the available options for managing my order. |

> These are example interactions. Actual functionality depends on the Zomato MCP tools enabled for your account.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and orchestration |
| ✨ **DeepSeek** | AI language model |
| 🔌 **Model Context Protocol** | AI-to-tool communication |
| 🍽️ **Zomato MCP** | Food-service integration |
| 🗂️ **Simple Memory** | Conversational context |
| 🧠 **AI Agent** | Reasoning and tool orchestration |
| 💬 **MCP Chat** | User interaction |
| 📄 **JSON** | Workflow export and configuration |

---

## 🚀 Installation and Setup

### 📋 Prerequisites

- An n8n instance (local or cloud)
- A Zomato account with applicable MCP access
- Zomato MCP OAuth credentials
- DeepSeek API access, or a supported n8n AI Gateway connection
- Internet connectivity

### Step 1 — Import the Workflow

Import `zomatobite-ai.json` into your n8n instance.

### Step 2 — Configure DeepSeek

Open the **DeepSeek Chat Model** node and connect it using your own credentials or a supported AI Gateway configuration.

### Step 3 — Configure Zomato MCP

Open the **Zomato MCP** node, verify the endpoint, and authorize the OAuth connection:

```text
https://mcp-server.zomato.com/mcp
```

### Step 4 — Verify the Agent Connections

Confirm these connections:

- MCP Chat → AI Agent
- DeepSeek Chat Model → AI Agent
- Simple Memory → AI Agent
- Zomato MCP → AI Agent

### Step 5 — Test the Assistant

Open **MCP Chat** and test restaurant discovery and ordering. Verify that the assistant presents the complete order summary and waits for explicit confirmation before attempting to place an order.

> 🔐 **Note:** Never publish OAuth credentials or tokens in the workflow export. Configure your own after importing.

---

## 🔐 Security and Order Confirmation

Food ordering involves personal and transaction-related information.

- Never publish OAuth credentials or access tokens
- Protect delivery addresses and personal information
- Review the permissions granted to the Zomato MCP connection
- Display the complete order summary before placement
- Require explicit user confirmation before placing an order
- Verify the final amount and delivery details returned by the service

> ⚠️ **Important:** A system prompt is an instruction to the AI Agent, not a guaranteed transaction safeguard. For production use, enforce confirmation at the workflow or tool-execution level, so an order cannot be placed without a verified confirmation.

---

## ⚠️ Current Implementation and Limitations

| Component | Current Implementation |
|---|---|
| 💬 Chat interface | n8n Chat Trigger |
| 🧠 AI orchestration | Single AI Agent |
| ✨ Language model | DeepSeek |
| 🍽️ External integration | Zomato MCP |
| 🔐 Authentication | MCP OAuth 2.0 |
| 🗂️ Conversational context | Simple Memory |
| ✅ Order confirmation | AI Agent system instruction only |

### 🔧 Important Considerations

1. **No enforced approval:** The exported workflow has no explicit confirmation-state handling and no separate approval node.
2. **Prompt-level safety only:** The agent follows the confirmation rule by instruction, so it is not guaranteed.
3. **Memory:** Simple Memory is conversational memory, not order history.
4. **Tool dependence:** Available operations depend on the tools the Zomato MCP server exposes.

Add a real approval step before treating this workflow as a production ordering system.

---

## 🔮 Future Enhancements

- [ ] Workflow-level approval step before order placement
- [ ] Restaurant recommendations based on preferences
- [ ] Personalized food suggestions
- [ ] Dietary preference management
- [ ] Order tracking and status updates
- [ ] Order history integration
- [ ] Spending and bill summaries
- [ ] Voice-based food ordering
- [ ] Langfuse integration for monitoring
- [ ] Promptfoo integration for AI evaluation

---

## 🧠 Technical Concepts Demonstrated

| Concept | Description |
|---|---|
| 🔌 **Model Context Protocol** | Standardized communication between an AI agent and external tools |
| 🌐 **Remote MCP Integration** | Connecting an agent to an external MCP server |
| 🔐 **OAuth Authentication** | Authorizing access to a user's account |
| 🤖 **AI Agent Orchestration** | Coordinating a language model, memory, and tools |
| 🧰 **Tool Calling** | Letting an agent invoke external capabilities |
| ✅ **Confirmation-Based Design** | Requiring user approval before a transaction |

---

## 🎓 Training Journey and Acknowledgement

This implementation is part of a **Four-Day Hands-on Agentic AI and n8n Training Journey**, which explored AI-powered workflow automation, agent architecture, integrations, and intelligent applications.

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Food ordering should be as simple as having a conversation.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🍕 ZomatoBite AI

**Bringing Conversational Intelligence to Food Ordering.**

Built with ❤️ using n8n, DeepSeek & Zomato MCP.

⭐ **Thanks for visiting!** ⭐

</div>
