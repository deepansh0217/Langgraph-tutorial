# LangGraph Workflows Collection

A collection of hands-on Jupyter notebooks demonstrating core patterns and concepts in **LangGraph** and **LangChain**, ranging from basic sequential state graphs to parallel execution, conditional routing, iterative self-reflection loops, chatbots, and persistence (time travel & fault tolerance).

---

## 📋 Table of Contents

- [Overview of Workflows](#-overview-of-workflows)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Usage](#-usage)
- [Core LangGraph Concepts Covered](#-core-langgraph-concepts-covered)

---

## 🗂 Overview of Workflows

### 1. Sequential Workflows
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **BMI Calculator** | A basic multi-step state graph (`calculate_bmi` → `label_bmi`) that computes Body Mass Index and categorizes it (`Underweight`, `Normal`, `Overweight`, `Obese`). Includes Mermaid graph visualization. | No |
| **Simple LLM Q&A** | A single-node workflow (`llm_qa`) that accepts a question in state, invokes `ChatOpenAI`, and stores the answer. | Yes |
| **Blog Post Generator** | A chained two-step LLM workflow (`create_outline` → `create_blog`) that first generates a detailed outline from a title and then writes a full blog post based on that outline. | Yes |

### 2. Parallel Workflows
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **Cricket Batsman Stats** | Fans out from `START` to compute Strike Rate (`calculate_sr`), Balls per Boundary (`calculate_bpb`), and Boundary Percentage (`calculate_boundary_percent`) in parallel, then merges results into a `summary` node. | No |
| **UPSC Essay Evaluator** | Evaluates an essay across three dimensions in parallel (`evaluate_language`, `evaluate_analysis`, `evaluate_thought`) using Pydantic structured outputs (`EvaluationSchema`). Uses `operator.add` as a state reducer to aggregate scores, then produces an `overall_feedback` summary and `avg_score`. | Yes |

### 3. Conditional Workflows
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **Quadratic Equation Solver** | Computes the equation string and discriminant ($b^2 - 4ac$), then routes conditionally (`check_condition`) to `real_roots`, `repeated_roots`, or `no_real_roots`. | No |
| **Customer Review Sentiment & Support** | Classifies a review's sentiment using structured output (`SentimentSchema`). Positive reviews route to `positive_response`; negative reviews route to `run_diagnosis` (`DiagnosisSchema`: issue type, tone, urgency) followed by an empathetic `negative_response`. | Yes |

### 4. Iterative Workflows
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **Tweet Generator & Optimizer** | Implements an evaluator-optimizer loop (`generate` → `evaluate` → `optimize` → `evaluate`). Evaluates tweets against originality, humor, punchiness, virality, and format criteria. Tracks `tweet_history` and `feedback_history`, stopping when approved or `max_iteration` is reached. | Yes |

### 5. Chatbot Workflow
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **Basic Chatbot** | A foundational conversational graph using `ChatState` with the built-in `add_messages` reducer to manage `BaseMessage` / `HumanMessage` objects. | Yes |

### 6. Persistence, Time Travel & Fault Tolerance
| Notebook Concept | Description | LLM Required |
| :--- | :--- | :---: |
| **Joke Generator with Checkpointing** | Uses `InMemorySaver` and `thread_id` configs to persist graph state across runs. Demonstrates `get_state()`, `get_state_history()`, **Time Travel** (re-invoking from a past `checkpoint_id`), and **State Updating** (`update_state()`). | Yes |
| **Fault Tolerance Simulation** | Simulates a crash/interruption (`KeyboardInterrupt`) during a long-running node (`step_2`) and shows how re-invoking with `None` and the same `thread_id` resumes execution from the last saved checkpoint. | No |

---

## ⚙️ Prerequisites

- **Python 3.10+** (notebooks were created with Python 3.11+)
- **OpenAI API Key** (required for LLM-based notebooks)
- **Jupyter Notebook / VS Code Jupyter Extension**

---

## 🚀 Installation & Setup

1. **Clone the repository** (or place the notebooks in a project folder):
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python -m venv myenv
   # On macOS/Linux:
   source myenv/bin/activate
   # On Windows:
   myenv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install langgraph langchain-openai langchain-core pydantic python-dotenv jupyter
   ```

4. **Configure environment variables**:
   Create a `.env` file in the root directory and add your OpenAI API key:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

---

## 💻 Usage

Launch Jupyter Notebook or open the `.ipynb` files in VS Code using the `myenv` kernel:

```bash
jupyter notebook
```

Run the cells sequentially in any notebook. For notebooks using `draw_mermaid_png()`, the compiled graph structure will render inline.

---

## 🧠 Core LangGraph Concepts Covered

- **State Management**: Defining typed schemas with `TypedDict` and combining concurrent updates with `Annotated` reducers (`operator.add`, `add_messages`).
- **Nodes & Edges**: Adding Python functions as nodes and connecting them with `START`, `END`, and directed edges.
- **Conditional Routing**: Dynamically choosing the next node using `add_conditional_edges()`.
- **Structured Outputs**: Enforcing reliable JSON/object responses from LLMs via Pydantic models and `.with_structured_output()`.
- **Cycles & Feedback Loops**: Building self-correcting iterative agents with loop counters (`iteration` / `max_iteration`).
- **Persistence**: Saving and inspecting execution snapshots using `InMemorySaver`, `thread_id`, `get_state_history()`, `update_state()`, and checkpoint recovery.