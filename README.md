<!-- LifeFlow-Ai -->
[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/bhavik0702/lifeflow-ai?utm_source=readme&utm_medium=badge)
<h1 align="center">LifeFlow-Ai 🚀</h1>
<p align="center">
  <img src="https://img.shields.io/github/stars/Bhavik0702/LifeFlow-Ai?style=social" alt="GitHub Stars">
  <img src="https://img.shields.io/github/forks/Bhavik0702/LifeFlow-Ai?style=social" alt="GitHub Forks">
  <img src="https://img.shields.io/github/license/Bhavik0702/LifeFlow-Ai" alt="License">
  <img src="https://img.shields.io/github/languages/top/Bhavik0702/LifeFlow-Ai" alt="Top Language">
</p>

---

## ✨ About LifeFlow-Ai

**LifeFlow-Ai** is an innovative AI-powered solution designed to enhance productivity, streamline workflows, and empower users with smart automation. Harness the power of cutting-edge technology to manage tasks, analyze patterns, and optimize your projects with style.

---

## 🚀 Features

- 🌟 **AI-Powered Task Management**
- 📊 **Realtime Analytics & Reporting**
- 🤖 **Automation of Repetitive Actions**
- 🎨 **Elegant, Responsive UI**
- 🔒 **Privacy-Focused & Secure**
- 🔌 **Easy Integration & Extensibility**

---

## 🔄 System Flow

```mermaid
flowchart TD

subgraph group_interface["CLI Interface"]
  node_cli_menu["CLI Agent Menu<br/>[main.py]"]
end

subgraph group_agents["Runtime Agents"]
  node_concierge_agent["Concierge Agent<br/>[concierge_agent.py]"]
  node_enterprise_agent["Enterprise Agent"]
  node_good_agent["Agents For Good<br/>[good_agent.py]"]
  node_freestyle_agent["Freestyle Agent<br/>[freestyle_agent.py]"]
  node_distilgpt2_model["DistilGPT-2 Pipeline"]
end

subgraph group_training["Training Pipeline"]
  node_train_concierge["Train Concierge<br/>[train_concierge.py]"]
  node_train_enterprise["Train Enterprise"]
  node_train_good["Train Good Agent"]
  node_generate_data["Generate Data<br/>[generate_data.py]"]
end

subgraph group_data_models["Data and Models"]
  node_tasks_data[("Tasks Dataset<br/>[tasks.csv]")]
  node_sales_data[("Sales Dataset<br/>[sales_data.csv]")]
  node_good_dataset[("Good Image Dataset")]
  node_concierge_model[("Concierge Model")]
  node_enterprise_model[("Enterprise Model")]
  node_good_model[("Good Agent CNN")]
end

node_user(("User"))

node_user -->|"selects agent"| node_cli_menu
node_cli_menu -->|"prioritizes task"| node_concierge_agent
node_cli_menu -->|"reports issue"| node_good_agent
node_cli_menu -->|"predicts sales"| node_enterprise_agent
node_cli_menu -->|"generates content"| node_freestyle_agent
node_concierge_agent -->|"loads model"| node_concierge_model
node_enterprise_agent -->|"loads model"| node_enterprise_model
node_good_agent -.->|"references model"| node_good_model
node_freestyle_agent -->|"loads pipeline"| node_distilgpt2_model
node_train_concierge -->|"reads dataset"| node_tasks_data
node_train_concierge -->|"writes model"| node_concierge_model
node_train_enterprise -->|"reads dataset"| node_sales_data
node_train_enterprise -->|"writes model"| node_enterprise_model
node_train_good -->|"checks dataset"| node_good_dataset
node_generate_data -->|"writes dataset"| node_tasks_data
node_generate_data -->|"writes dataset"| node_sales_data
node_generate_data -->|"creates folders"| node_good_dataset

click node_cli_menu "https://github.com/bhavik0702/lifeflow-ai/blob/main/main.py"
click node_concierge_agent "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/concierge_agent.py"
click node_enterprise_agent "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/enterprise_agent.py"
click node_good_agent "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/good_agent.py"
click node_freestyle_agent "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/freestyle_agent.py"
click node_train_concierge "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/train_concierge.py"
click node_train_enterprise "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/train_enterprise.py"
click node_train_good "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/agents/train_good_agent.py"
click node_generate_data "https://github.com/bhavik0702/lifeflow-ai/blob/main/generate_data.py"
click node_tasks_data "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/data/tasks.csv"
click node_sales_data "https://github.com/bhavik0702/lifeflow-ai/blob/main/LifeFlowAI/data/sales_data.csv"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_cli_menu,node_user toneBlue
class node_concierge_agent,node_enterprise_agent,node_good_agent,node_freestyle_agent,node_distilgpt2_model toneAmber
class node_train_concierge,node_train_enterprise,node_train_good,node_generate_data toneMint
class node_tasks_data,node_sales_data,node_good_dataset,node_concierge_model,node_enterprise_model,node_good_model toneRose
```

---

## 📦 Installation

```bash
git clone https://github.com/Bhavik0702/LifeFlow-Ai.git
cd LifeFlow-Ai
# Follow setup instructions as needed (see below)
```
<sub>**_Note:_** See [Requirements](#requirements) for prerequisites.</sub>

---

## 🔰 Requirements

- Python >= 3.8
- Node.js >= 18 (if using the frontend)
- Other dependencies as listed in [`requirements.txt`](requirements.txt) or [`package.json`](package.json)

---

## ⚡ Quick Start

1. **Clone the repository:**  
   `git clone https://github.com/Bhavik0702/LifeFlow-Ai.git`

2. **Set up environment:**  
   Install dependencies using  
   `pip install -r requirements.txt` (for Python)  
   `npm install` (for Node.js/frontend)

3. **Run the application:**  
   - Follow the instructions in [`docs/USAGE.md`](docs/USAGE.md) or below.

---

## 👀 Usage

```bash
python main.py
# or 
npm start
```
<sub>**_Tip:_** Explore the UI at [localhost:3000](http://localhost:3000) (if available)</sub>

---

## 📚 Documentation

- See [`docs/`](docs/) folder for detailed guides.
- [Usage Guide](docs/USAGE.md)
- [API Reference](docs/API.md)
- [Contributing](CONTRIBUTING.md)

---

## 🤝 Contributing

We welcome contributions!  
Please read our [Contributing Guidelines](CONTRIBUTING.md) first.

---

## 💬 Community & Support

- Open an [issue](https://github.com/Bhavik0702/LifeFlow-Ai/issues) for bug reports or feature requests
- Join discussions via [GitHub Discussions](https://github.com/Bhavik0702/LifeFlow-Ai/discussions)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center"><b>Made with ❤️ by <a href="https://github.com/Bhavik0702">Bhavik0702</a></b></p>
