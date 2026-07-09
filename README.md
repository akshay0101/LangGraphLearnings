# LangGraph Learnings 🦜🕸️

Welcome to the **LangGraph Learnings** repository! This project serves as a structured sandbox and learning log for mastering stateful multi-agent systems using **LangGraph**, **LangChain**, and various LLM providers.

## 🚀 Repository Structure

The project contains progressive Jupyter Notebooks to explore the fundamentals of LangGraph:

- **[0_test_installation.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/0_test_installation.ipynb)**: Verifies the local development environment and imports.
- **[1_bmi.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/1_bmi.ipynb)**: Illustrates the basics of State, Nodes, and Edges in LangGraph.
- **[2_simple_llm.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/2_simple_llm.ipynb)**: Implements a stateful agent powered by a Large Language Model.
- **[batsman_summary.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/batsman_summary.ipynb)**: Demonstrates parallel node execution (fan-out) and state merging patterns.

---

## 💡 Key Concept: Parallel Execution & State Updates

When running nodes in parallel (fan-out), LangGraph executes them concurrently and merges their updates at the end of the step.

### ❌ The Wrong Way: Returning the Entire State
If parallel nodes modify the state in place and return the entire state object, LangGraph receives multiple updates for the same unmodified keys (e.g. `ball`, `runs`) at the same time:

```python
# This causes: InvalidUpdateError: At key 'ball': Can receive only one value per step.
def calculate_sr(state: BatsmanSummary) -> BatsmanSummary:
    state['sr'] = (state['runs'] / state['ball']) * 100
    return state
```

###  The Correct Way: Returning Deltas
Nodes should only return a dictionary of the **specific keys they are updating**. LangGraph automatically merges these updates back into the main state:

```python
# Correct pattern: Return only the update
def calculate_sr(state: BatsmanSummary):
    return {"sr": (state['runs'] / state['ball']) * 100}
```

---

## 🛠️ Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/akshay0101/LangGraphLearnings.git
cd LangGraphLearnings
```

### 2. Activate Virtual Environment
A virtual environment (`myenv`) is used for managing dependencies:
```powershell
# Windows (PowerShell)
.\myenv\Scripts\Activate.ps1

# macOS/Linux
source myenv/bin/activate
```

### 3. Install Dependencies
```bash
pip install langgraph langchain-openai python-dotenv ipykernel
```

### 4. Configure Environment Variables
Create a `.env` file in the root of the project to store your API keys safely:
```env
OPENAI_API_KEY="your-api-key-here"
```
