## 🧠 Code Assistant (CodeLlama-Powered)
🚀 Your Local AI Coding Partner — Powered by Meta’s CodeLlama

This project is a lightweight, privacy-first code assistant built on top of CodeLlama, designed to help developers generate, debug, and explain code directly from natural language prompts — all running locally.

🧩 Overview

Code Assistant enables developers to interact with the CodeLlama model through a simple Python interface or web API.

It acts as a smart code companion, capable of:

💬 Understanding developer queries in plain English

🧠 Generating optimized, context-aware code snippets

🔍 Explaining code logic or refactoring suggestions

⚙️ Running locally via Ollama
 — no cloud dependency

🏗️ Architecture
└── Code-Assistant_Codellama/
    ├── app.py              # Main application entrypoint (backend interface)
    ├── Modelfile           # CodeLlama configuration for Ollama
    ├── requirements.txt    # Python dependencies (if applicable)
    └── README.md           # Project documentation

🔧 Key Components

- Modelfile
Defines the base model (e.g. codellama:13b) and configuration for Ollama to load the model locally.

- app.py
Backend service that connects to the Ollama model API and exposes endpoints for:

Sending user prompts

Receiving generated code or explanations

Optional web UI / CLI for quick interaction

## ⚙️ Installation

1️⃣ Clone the Repository
```bash
git clone https://github.com/SachdevaVansh/Code-Assistant_Codellama.git
cd Code-Assistant_Codellama
```

2️⃣ Install Dependencies

Make sure Python ≥3.8 is installed.

```bash
pip install -r requirements.txt
```

3️⃣ Install Ollama and CodeLlama

Download Ollama (for Windows/Mac/Linux):
👉 https://ollama.ai/download

Then pull the CodeLlama model:
```bash
ollama pull codellama
```
4️⃣ Run the App
```bash
python app.py
```

If it’s a Flask/FastAPI server, you can access it at:
```bash
➡️ http://127.0.0.1:5000
```
 (or as defined in the app)

🧠 Example Usage

🗨️ Ask for Code

>>> "Write a Python function to remove duplicates from a list while preserving order."


🧾 Output

def remove_duplicates(seq):
    seen = set()
    return [x for x in seq if not (x in seen or seen.add(x))]

🧩 Explain Code
>>> "Explain what this code does:\nfor i in range(10): print(i*i)"


🧾 Output

This loop prints the square of each number from 0 to 9.

📦 Example Modelfile
FROM codellama:13b
PARAMETER temperature 0.7
PARAMETER top_p 0.9
TEMPLATE "You are a helpful code assistant. Respond with clear, commented code examples."

💡 Future Improvements

🖥️ Add interactive web UI using Streamlit or React

🧠 Integrate with LangChain for contextual multi-turn coding help

☁️ Optional deployment using Docker + FastAPI + AWS EC2

🧩 Plugin support for VS Code or Jupyter

👨‍💻 Author

Vansh Sachdeva
🎓 M.Tech, IIT Kharagpur| Data & AI Enthusiast
💼 Focus: AI Engineering | Generative AI | MLOps | LLM Fine-tuning
