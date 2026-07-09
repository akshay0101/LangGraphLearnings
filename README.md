# LangGraph Learnings 🦜🕸️

Welcome to the **LangGraph Learnings** repository! This project serves as a structured sandbox and learning log for mastering stateful multi-agent systems using **LangGraph**, **LangChain**, and various LLM providers (such as OpenAI and Google Gemini).

## 🚀 Repository Structure

The project is structured as a series of progressive Jupyter Notebooks designed to explore the fundamentals of LangGraph step-by-step:

- **[0_test_installation.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/0_test_installation.ipynb)**: Verifies the local development environment, ensuring all package dependencies (`langgraph`, `langchain`, `python-dotenv`) are installed and importing correctly.
- **[1_bmi.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/1_bmi.ipynb)**: Illustrates the basics of State, Nodes, and Edges in LangGraph through a practical, state-based BMI calculator agent.
- **[2_simple_llm.ipynb](file:///c:/Users/User/.gemini/antigravity-ide/scratch/langraph/2_simple_llm.ipynb)**: Implements a simple stateful agent powered by a Large Language Model (LLM), showing how to hook up model calls and maintain conversation memory.

---

## 🛠️ Setup & Installation

Follow these steps to set up the project locally:

### 1. Clone the Repository
```bash
git clone https://github.com/akshay0101/LangGraphLearnings.git
cd LangGraphLearnings
```

### 2. Set Up a Virtual Environment
A virtual environment (`myenv`) is used to isolate project dependencies.

```powershell
# Create virtual environment (if not already done)
python -m venv myenv

# Activate the virtual environment
# On Windows (PowerShell):
.\myenv\Scripts\Activate.ps1
# On macOS/Linux:
source myenv/bin/activate
```

### 3. Install Dependencies
Install the required LangGraph and LLM packages:
```bash
pip install langgraph langchain-openai python-dotenv ipykernel
```

### 4. Configure Environment Variables
Create a `.env` file in the root of the project to store your API keys safely (this file is excluded from git):

```env
OPENAI_API_KEY="your-api-key-here"
```

---

## 📓 Running the Notebooks
To run the notebooks in your preferred editor or Jupyter interface:
1. Open any of the `.ipynb` files.
2. Select the `myenv` environment as your Jupyter kernel.
3. Execute the cells step-by-step to see LangGraph in action.
