<div align="center">

# 🤖 AI Agent Design Patterns

**Six agent design patterns, each built twice: once in LangGraph and once in CrewAI**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

🎥 [LangGraph walkthrough](https://youtu.be/llOUHhb2NZs) · [CrewAI walkthrough](https://youtu.be/woS4tGbyAOQ)

</div>

---

## 💡 About

The patterns follow Anthropic's article [**Building Effective Agents**](https://www.anthropic.com/engineering/building-effective-agents), which argues that reliable LLM applications are built from a few simple, composable patterns rather than complex frameworks.

Building each pattern in **two frameworks** shows how the same idea maps onto different tools:

- **LangGraph** models the agent as an explicit graph of steps and shared state.
- **CrewAI** models it as a crew of role-based agents working through tasks.

Runs are traced in **LangSmith**. Most notebooks use OpenAI GPT-3.5-Turbo; the CrewAI tool-using agent uses CrewAI's default OpenAI model.

---

## 🧩 The patterns

| # | Pattern | How it works | LangGraph | CrewAI |
|:-:|---|---|:-:|:-:|
| 1 | 🔗 **Prompt chaining** | Each step's output becomes the next step's input | [Notebook](<langgraph/Pattern_1_Prompt_Chaining_(LangGraph).ipynb>) · [Colab](https://colab.research.google.com/drive/1y1rvdHEbytBuEu-7HqTMQBsIVxlIF9R1?usp=sharing) | [Notebook](<crewai/Pattern_1_Prompt_Chaining_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/1nX_sAUSp7DWxPo8fCuzP5cix0tnNImEa?usp=sharing) |
| 2 | ⚡ **Parallelization** | Several LLM calls run side by side and their results are combined | [Notebook](<langgraph/Pattern_2_Parallelization_(LangGraph).ipynb>) · [Colab](https://colab.research.google.com/drive/1OL2bSeorb978OrJ86TK55FZLhzicLERI?usp=sharing) | [Notebook](<crewai/Pattern_2_Parallelization_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/1WNIuNsupNVXmVq-RXQ5A5fl9P7Xl7tmf?usp=sharing) |
| 3 | 🔀 **Routing** | Classifies the input and sends it to the right handler (example: LinkedIn content) | [Notebook](<langgraph/Pattern_3__Routing_(LangGraph)_with_LinkedIn_Content.ipynb>) · [Colab](https://colab.research.google.com/drive/1nhGGWXeSz5sVIeSXdJCj0TsDyON9aq0e?usp=sharing) | [Notebook](<crewai/Pattern_3_Routing_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/1AZ6IYWws3n8KSIXf0gdJYWdHk3ErFj3K?usp=sharing) |
| 4 | 🧭 **Orchestrator–worker** | A lead agent splits the task and hands parts to worker agents | [Notebook](<langgraph/Pattern_4_Orchestrator_Worker_Pattern_(LangGraph).ipynb>) · [Colab](https://colab.research.google.com/drive/1vw7a_dkug5pp9cT49IA-Z3Ea8X6IM2kn?usp=sharing) | [Notebook](<crewai/Pattern_4_Orchestrator_Worker_Pattern_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/1HRxGrOVcJE9MoXw_Yz2gwvjZof0k2rdN?usp=sharing) |
| 5 | 🔁 **Reactive agent** | The agent decides its next step based on what it just observed | [Notebook](<langgraph/Pattern_5_Reactive_Agent_Pattern_(LangGraph).ipynb>) · [Colab](https://colab.research.google.com/drive/1PtytD1O0Lz2Y0fkXBK79riyGtPtMmilr?usp=sharing) | [Notebook](<crewai/Pattern_5_Reactive_Agent_Pattern_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/1fD89OyXOkTYri0DhDsBpkWjPLK90xe7S?usp=sharing) |
| 6 | 🛠️ **Tool-using agent** | The agent calls Python functions (tools) to get the information it needs | [Notebook](<langgraph/Pattern_6_Tool_Using_Agent_Pattern_(LangGraph).ipynb>) · [Colab](https://colab.research.google.com/drive/1EZev2H4Md8T5uTf3r4ItJnhkalh3gS4Q?usp=sharing) | [Notebook](<crewai/Pattern_6_Tool_Using_Agent_Pattern_(CrewAI).ipynb>) · [Colab](https://colab.research.google.com/drive/10JpZ43zRET3H-IdG7Un342GYrKj6eCY6?usp=sharing) |

> **Note:** two LangGraph notebooks show the pattern's structure with plain Python steps instead of LLM calls: prompt chaining (pattern 1), and the tool-using agent (pattern 6), which runs a calculator tool through the graph. The CrewAI versions of both patterns use an LLM agent.

---

## 🗂️ Repository layout

```
ai-agent-design-patterns/
├── langgraph/   # 6 patterns as LangGraph state graphs
└── crewai/      # the same 6 patterns as CrewAI crews
```

## ▶️ Running the notebooks

1. Open a notebook in Google Colab.
2. Run all cells. The notebook asks for your **OpenAI API key** and **LangSmith API key** with a hidden prompt, so keys are never saved in the notebook.
3. Open your LangSmith project to see the trace of each run.

<div align="center">
<sub>Built as part of CMPE 258 (Deep Learning) · MS Software Engineering · San José State University · Spring 2025</sub>
</div>
