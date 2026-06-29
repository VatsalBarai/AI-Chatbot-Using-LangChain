# AI-Chatbot-Using-LangChain
# AI Travel Assistant using LangChain v1, Groq & Custom Tools

An AI-powered travel assistant built with **LangChain v1**, **Groq Llama 3.3**, and **custom tools**. The agent can intelligently decide when to use external tools such as web search and weather APIs to answer user queries.

This project demonstrates the modern **tool-calling agent architecture** introduced in LangChain v1, replacing the older ReAct + AgentExecutor workflow.

---

## 🚀 Features

* AI Agent powered by **Groq Llama 3.3**
* Web Search using **DuckDuckGo Search**
* Live Weather Information using **Weather API**
* Automatic Tool Selection
* Multi-step reasoning using Tool Calling
* Built using the latest **LangChain v1 Agent API**

---

## 🛠 Tech Stack

* Python
* LangChain v1
* Groq API
* DuckDuckGo Search (DDGS)
* Weather API
* Google Colab

---

## 📂 Project Workflow

```text
User Query
     │
     ▼
 LangChain Agent
     │
     ▼
Decides Required Tool
     │
     ├───────────────┐
     ▼               ▼
DuckDuckGo      Weather API
 Search            Tool
     │               │
     └───────┬───────┘
             ▼
      Tool Responses
             ▼
     Groq LLM Generates
        Final Answer
```

---

## Example Query

```text
Find the best place to visit in Jamnagar in the evening, then find its current sunset timings.
```

### Sample Output

```text
The best place to visit in Jamnagar in the evening is the Khijadiya Bird Sanctuary.

Current Sunset Time:
07:38 PM
```

---

## Project Structure

```
.
├── AI_Travel_Assistant.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## API Keys Required

Create the following secrets in Google Colab:

```
GROQ_API_KEY
WEATHER_API_KEY
```

These keys are securely accessed using Colab Secrets.

---

## Concepts Demonstrated

* LangChain v1 Agent Creation
* Custom Tool Development
* Tool Calling
* Function Calling
* Prompt Engineering
* External API Integration
* Multi-step Agent Execution

---

## Major Migration from Older LangChain

| Older LangChain        | LangChain v1                       |
| ---------------------- | ---------------------------------- |
| `create_react_agent()` | `create_agent()`                   |
| `AgentExecutor`        | Built into Agent                   |
| `hub.pull()`           | `system_prompt=`                   |
| `response["output"]`   | `response["messages"][-1].content` |
| ReAct Prompt           | Native Tool Calling                |

---

## Future Improvements

* Conversation Memory
* Streaming Responses
* Multi-Agent Workflow using LangGraph
* Retrieval-Augmented Generation (RAG)
* MCP (Model Context Protocol) Integration

---

## Learning Outcomes

Through this project, I learned:

* Building AI agents using LangChain v1
* Integrating Large Language Models with external tools
* Creating custom tools using the `@tool` decorator
* Working with Groq-hosted LLMs
* Implementing intelligent tool calling
* Understanding the migration from ReAct agents to the modern LangChain Agent API

---

## License

This project is intended for educational and learning purposes.
