 # 🛡️ NETWORK AI

### Intelligent Network Security & Threat Detection Platform

<p align="center"
  <img src="https://img.shields.io/badge/AI-Powered-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Cybersecurity-Intelligence-00BFFF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black"  # 🌐 WebMind-AI
### 🧠 AI-Powered Website Intelligence & Knowledge Assistant

<p align="center">

**Transform Websites Into Intelligent Knowledge.**

</p>

<p align="center">

[![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![AI](https://img.shields.io/badge/AI-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![RAG](https://img.shields.io/badge/Architecture-RAG-8B5CF6?style=for-the-badge)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## ✨ Overview

**WebMind-AI** is an intelligent website analysis and knowledge discovery platform that transforms web content into meaningful insights using Artificial Intelligence and Retrieval-Augmented Generation (RAG).

Instead of manually reading lengthy webpages, users can provide a website URL, automatically extract its content, and interact with the information through natural-language questions.

WebMind-AI combines web scraping, intelligent text processing, semantic search, vector embeddings, and AI-powered reasoning into one streamlined experience.

## 🚀 Key Features

| Feature | Description |
|---|---|
| 🌐 Website Intelligence | Analyze website content through URL-based indexing |
| 🔎 Smart Web Crawling | Extract meaningful content from webpages |
| 🧹 Content Processing | Clean and preprocess extracted text |
| ✂️ Intelligent Chunking | Divide content into searchable text segments |
| 🧠 AI Embeddings | Convert content into semantic vector representations |
| 🗂️ Vector Database | Store and retrieve website knowledge efficiently |
| 💬 AI Question Answering | Ask questions directly about indexed websites |
| 🎯 Context-Aware Responses | Generate answers using retrieved website information |
| 📊 Website Analytics | Explore indexed content and knowledge statistics |
| ⚡ Semantic Search | Retrieve relevant content based on meaning |
| 💾 Website Caching | Reduce repeated processing through caching |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    B --> C[Website URL]
    C --> D[Web Scraper]
    D --> E[Content Extraction]
    E --> F[Text Cleaning]
    F --> G[Text Chunking]
    G --> H[AI Embeddings]
    H --> I[Vector Database]
    I --> J[Semantic Retrieval]
    J --> K[RAG Pipeline]
    K --> L[Gemini AI]
    L --> M[Context-Aware Answer]
    M --> B
```

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| AI Model | Google Gemini |
| AI Architecture | Retrieval-Augmented Generation |
| Web Scraping | BeautifulSoup, Requests |
| Text Processing | LangChain |
| Vector Database | ChromaDB |
| Configuration | python-dotenv |

## 📂 Project Structure

```text
WebMind-AI/
│
├── app.py
├── index_data.py
├── query_data.py
├── requirements.txt
│
├── scraper/
│   └── Website content extraction
│
├── preprocessing/
│   └── Text cleaning and chunking
│
├── embeddings/
│   └── Embedding generation
│
├── vectordb/
│   └── Vector storage and retrieval
│
├── rag/
│   └── Retrieval and answer generation
│
├── utils/
│   └── Common utilities
│
├── cache/
│   └── Website caching
│
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/Alwin0606/WebMind-AI.git
cd WebMind-AI
```

### 2. Create Virtual Environment

```bash
py -3.13 -m venv .venv
```

### 3. Activate Environment

**Windows PowerShell**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Replace the placeholder with your API key.

### 6. Launch Application

```bash
streamlit run app.py
```

The application will open in your browser:

```text
http://localhost:8501
```

## 🔍 How WebMind-AI Works

1. **Submit Website:** Enter a public website URL.
2. **Extract Content:** The crawler retrieves relevant webpage information.
3. **Process Content:** HTML is cleaned and converted into readable text.
4. **Generate Embeddings:** Text chunks are transformed into vector embeddings.
5. **Index Knowledge:** Embeddings are stored in ChromaDB.
6. **Ask Questions:** Users submit questions in natural language.
7. **Retrieve Context:** Semantic search finds relevant website content.
8. **Generate Answers:** Gemini produces context-aware responses based on retrieved information.

## 💡 Use Cases

- 📚 Research and knowledge discovery
- 📖 Website documentation analysis
- 🎓 Educational content exploration
- 🏢 Business website intelligence
- 📰 Article summarization and analysis
- 💻 Technical documentation assistance
- 🔎 Information extraction from public websites

## 🔐 Security & Responsible Usage

- Protect API keys using environment variables.
- Never commit `.env` files or credentials.
- Respect website terms of service and crawling restrictions.
- Follow robots.txt policies where applicable.
- Apply reasonable request limits and timeouts.
- Avoid crawling private, restricted, or unauthorized content.

## 🔮 Future Roadmap

- [ ] Multi-website knowledge indexing
- [ ] Advanced conversational memory
- [ ] Source citations for AI responses
- [ ] PDF and document intelligence
- [ ] Hybrid search using keyword and vector retrieval
- [ ] Advanced website analytics
- [ ] User authentication and workspace management
- [ ] Improved crawling and content extraction
- [ ] Docker-based deployment
- [ ] Enterprise knowledge management integration

## 👨‍💻 Developer

**Alwin0606**

GitHub: [@Alwin0606](https://github.com/Alwin0606)

Project Repository: [WebMind-AI](https://github.com/Alwin0606/WebMind-AI)

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">

### 🌐 WebMind-AI

**Understand the Web. Discover Knowledge. Think Smarter.**

⭐ If you find this project useful, consider giving it a star!

</p>

  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
</p>

<p align="center">
  <b>Monitor Networks. Detect Threats. Protect Digital Infrastructure.</b>
</p>

---

## 🚀 Overview

**Network AI** is an intelligent network security and monitoring platform designed to analyze network activity, monitor system performance, and identify potentially suspicious connections using machine learning and rule-based detection techniques.

The platform combines real-time system monitoring, network connection analysis, anomaly detection, and security reporting into a unified cybersecurity workspace.

Built with React, TypeScript, Python, FastAPI, and Scikit-learn, Network AI aims to simplify network security monitoring through intelligent analysis and an intuitive dashboard.

## ✨ Key Features

### 📊 1. Intelligent Network Dashboard
- Live CPU utilization monitoring.
- Memory and disk usage tracking.
- System health information.
- Network interface monitoring.
- Automatic dashboard refresh every 5 seconds.

### 🛡️ 2. Threat Detection Engine
- Rule-based suspicious connection detection.
- Process-level connection analysis.
- Remote IP and port monitoring.
- Threat severity classification.
- Security indicator visualization.

### 🤖 3. Machine Learning Anomaly Detection
- Isolation Forest-based anomaly detection.
- Identification of unusual network activity.
- Automated analysis of network-related data.
- Foundation for advanced behavioral detection.

### 🌐 4. Network Monitoring
- Active network connection monitoring.
- Network interface information.
- Incoming and outgoing traffic statistics.
- Connection activity analysis.

### 🔍 5. Connection Risk Analysis
- Local and remote connection inspection.
- Process identification.
- Port-level analysis.
- Suspicious connection assessment.

### 📑 6. Security Reporting
- Automated security report generation.
- JSON-based report storage.
- Structured security findings.
- Monitoring and detection information.

## 🖥️ Dashboard Modules

| Module | Description |
|---|---|
| Overview | System health and security dashboard |
| Network Monitor | Network activity and interface monitoring |
| Threat Detection | Suspicious connection identification |
| Network Interfaces | Interface and system information |

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Anomaly Detection | Isolation Forest |
| Network Analysis | Python Network Monitoring |
| Data Visualization | Recharts |
| API Communication | REST API |
| Development | VS Code, Git, GitHub |

## 🏗️ System Architecture

```text
                 NETWORK AI
                      |
          +-----------+-----------+
          |                       |
      FRONTEND                 BACKEND
          |                       |
   React + TypeScript          FastAPI
          |                       |
   Security Dashboard       API Services
          |                       |
   +------+------+         +------+------+
   |      |      |         |      |      |
Overview Network Threat  Monitor Detection Reports
          |                       |
          +-----------+-----------+
                      |
              ANALYSIS ENGINE
                      |
             +--------+--------+
             |                 |
        Rule-Based         Machine Learning
        Detection          Isolation Forest
             |                 |
             +--------+--------+
                      |
              Security Insights
                      |
               JSON Reports
```

## 📂 Project Structure

```text
Network-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── main.py
│   │   └── ...
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

*The structure above represents the main project architecture; retain the actual filenames and directories present in the repository.*

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.13+
- Node.js and npm
- Git
- Visual Studio Code

### 1. Clone Repository

```powershell
git clone https://github.com/Alwin0606/Network-AI.git
```

### 2. Navigate to Project

```powershell
cd Network-AI
```

### 3. Backend Setup

```powershell
cd backend

py -3.13 -m venv .venv

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 4. Start Backend Server

```powershell
python -m uvicorn backend.app.main:app --reload
```

If running from inside the backend directory, use the import path configured for that directory.

Backend API:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open another PowerShell terminal:

```powershell
cd frontend

npm install

npm run dev
```

Frontend:

```text
http://localhost:5173
```

## 🔌 API Endpoints

| Endpoint | Function |
|---|---|
| `/api/v1/health` | Backend health status |
| `/api/v1/monitoring` | System performance monitoring |
| `/api/v1/analyze` | Analysis operations |
| `/api/v1/ml-detection` | Machine learning detection |
| `/api/v1/network-traffic` | Network traffic information |
| `/api/v1/connections` | Active connection information |
| `/api/v1/security/connection-analysis` | Connection risk analysis |
| `/api/v1/security/report` | Security report generation |

## 🔐 Security & Reliability

- Structured API architecture.
- Input validation and error handling.
- Separation of frontend and backend services.
- Environment-based configuration.
- Machine learning-assisted anomaly detection.
- Security reporting and monitoring.

## 🗺️ Future Enhancements

- [ ] Advanced real-time packet inspection.
- [ ] Network device discovery.
- [ ] IP reputation and threat intelligence integration.
- [ ] Advanced behavioral threat detection.
- [ ] Real-time security notifications.
- [ ] Historical network analytics.
- [ ] Advanced attack pattern recognition.
- [ ] PostgreSQL integration.
- [ ] Docker-based deployment.
- [ ] Enterprise security management.

## 🎯 Project Vision

Network AI aims to build an intelligent cybersecurity platform that helps identify unusual network behavior, improve visibility into system activity, and support faster security investigations.

The long-term vision is to evolve into a scalable network security intelligence solution.

## ⚠️ Disclaimer

Network AI is developed for educational, research, and authorized network security monitoring purposes. Users must obtain appropriate authorization before monitoring or analyzing networks and systems. Anomaly detection results are indicators for investigation and should not be treated as definitive proof of malicious activity.

## 👨‍💻 Developer

**Alwin0606**

GitHub: https://github.com/Alwin0606

## 📜 License

This project is distributed under the MIT License. Refer to the repository's LICENSE file for details.

---

<p align="center">
  <b>🛡️ NETWORK AI</b>
  <br/>
  <i>Intelligent Monitoring. Proactive Detection. Stronger Security.</i>
  <br/><br/>
  ⭐ If you find this project interesting, consider giving it a star!
</p>
