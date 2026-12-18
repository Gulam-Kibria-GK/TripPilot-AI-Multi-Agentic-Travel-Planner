# ✈️ TripPilot AI – Multi-Agentic Travel Planner

**An AI-powered travel planning system that uses multiple specialised AI agents to research flights, discover hotels, generate personalised itineraries and estimate travel expenses.**

---

## 📌 Overview

TripPilot AI is a multi-agentic travel planning application designed to simplify the travel planning process using Artificial Intelligence.

Users can submit travel requirements in natural language, including destination, departure location, travel dates, number of travellers and budget. The system processes these requirements through specialised AI agents and generates a structured travel plan.

## 🎯 Project Objectives

- Develop an AI-powered multi-agent travel planning system.
- Automate travel research using specialised AI agents.
- Retrieve flight information through external APIs.
- Research hotels and destinations using web search.
- Generate personalised day-by-day itineraries.
- Estimate travel expenses and organise budget information.
- Maintain workflow states using PostgreSQL.

## ✨ Key Features

- **AI-Powered Travel Planning:** Accepts natural-language travel requests.
- **Flight Research:** Retrieves available flight information using AviationStack API.
- **Hotel Research:** Discovers accommodation options using Tavily Search API.
- **Itinerary Generation:** Creates personalised daily travel schedules.
- **Budget Estimation:** Organises estimated expenses into different categories.
- **Multi-Agent Architecture:** Coordinates specialised agents using LangGraph.
- **Workflow Persistence:** Stores workflow checkpoints using PostgreSQL.
- **PDF Export:** Allows users to copy and download generated travel plans.

## 🏗️ System Architecture

TripPilot AI uses a sequential multi-agent workflow orchestrated by LangGraph.

```mermaid
flowchart TD
    A[User Travel Request] --> B[FastAPI Backend]
    B --> C[LangGraph Workflow]

    C --> D[Flight Research Agent]
    D --> E[Hotel Research Agent]
    E --> F[Itinerary Generation Agent]
    F --> G[Final Response Agent]

    D --> H[AviationStack API]
    E --> I[Tavily Search API]

    F --> J[Groq LLM]
    G --> J

    C --> K[PostgreSQL Checkpointing]

    G --> L[Final Travel Plan]
    L --> M[Web Interface]
    M --> N[Copy or Download PDF]
```

### Agent Responsibilities

| Agent                      | Responsibility                                                 |
| -------------------------- | -------------------------------------------------------------- |
| Flight Research Agent      | Retrieves relevant flight information using AviationStack.     |
| Hotel Research Agent       | Searches for hotel and accommodation information using Tavily. |
| Itinerary Generation Agent | Generates personalised day-by-day travel itineraries.          |
| Final Response Agent       | Combines available information into a structured travel plan.  |

## 🛠️ Technology Stack

| Technology              | Purpose                               |
| ----------------------- | ------------------------------------- |
| Python 3.11             | Main programming language             |
| LangGraph               | Multi-agent workflow orchestration    |
| Groq API                | Large Language Model inference        |
| ChatGroq                | LLM integration                       |
| AviationStack API       | Flight information retrieval          |
| Tavily Search API       | Hotel and destination research        |
| FastAPI                 | Backend API development               |
| PostgreSQL              | Persistent data storage               |
| LangGraph PostgresSaver | Workflow checkpointing                |
| HTML                    | Frontend structure                    |
| CSS                     | Frontend styling                      |
| JavaScript              | Frontend functionality                |
| Marked.js               | Markdown rendering                    |
| html2pdf.js             | PDF generation                        |
| Render                  | Cloud deployment and database hosting |

## 📂 Project Structure

```text
TripPilot-AI-Multi-Agentic-Travel-Planner/
│
├── backend.py
├── app.py
├── requirements.txt
├── .env
├── .env.example
│
├── tools/
│   ├── flight_tool.py
│   └── tavily_tool.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Gulam-Kibria-GK/TripPilot-AI-Multi-Agentic-Travel-Planner.git
```

### 2. Navigate to the Project Directory

```bash
cd TripPilot-AI-Multi-Agentic-Travel-Planner
```

### 3. Create a Virtual Environment

```bash
python -m venv travel
```

Activate the environment.

**Windows:**

```bash
travel\Scripts\activate
```

**Linux / macOS:**

```bash
source travel/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key

DEFAULT_ORIGIN_IATA=DAC

DATABASE_URL=your_postgresql_connection_string

LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=TripPilot
```

**Important:** Never upload your `.env` file, API keys or database credentials to GitHub. Add `.env` to your `.gitignore` file.

### 6. Run the Application

```bash
uvicorn app:app --reload
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

## 🔄 Workflow

1. **User Input:** The user submits a travel request through the web interface.
2. **Backend Processing:** FastAPI receives the request and initiates the LangGraph workflow.
3. **Flight Research:** The Flight Research Agent retrieves available flight information using AviationStack.
4. **Hotel Research:** The Hotel Research Agent searches for accommodation information using Tavily.
5. **Itinerary Generation:** The Itinerary Generation Agent uses the collected information and Groq LLM to generate a personalised itinerary.
6. **Final Response:** The Final Response Agent combines the available information into a structured travel plan.
7. **Persistence:** PostgreSQL stores workflow checkpoints through LangGraph.
8. **Output:** The frontend displays the generated plan, with options to copy or download it as a PDF.

## 📊 Generated Travel Plan

The application organises the final travel plan into five main sections.

| Section              | Description                                                                           |
| -------------------- | ------------------------------------------------------------------------------------- |
| Trip Summary         | Destination, departure, duration, travellers and travel purpose.                      |
| Flight Information   | Airline, flight number, departure, arrival and flight status where available.         |
| Hotel Suggestions    | Hotel names, locations, estimated prices, features and booking links where available. |
| Day-by-Day Itinerary | Daily activities, sightseeing locations and transport suggestions.                    |
| Estimated Budget     | Estimated expenses and total travel budget breakdown.                                 |

## 🔌 External APIs and Services

| Service                                          | Usage                                         |
| ------------------------------------------------ | --------------------------------------------- |
| [Groq](https://groq.com/)                        | LLM inference for AI-powered travel planning. |
| [AviationStack](https://aviationstack.com/)      | Flight information retrieval.                 |
| [Tavily](https://tavily.com/)                    | Web search for hotels and travel research.    |
| [PostgreSQL](https://www.postgresql.org/)        | Persistent workflow storage.                  |
| [LangSmith](https://www.langchain.com/langsmith) | AI workflow tracing and monitoring.           |
| [Render](https://render.com/)                    | Application deployment and database hosting.  |

## ⚠️ Limitations

- AviationStack does not provide flight ticket prices through the API used in this project.
- Hotel prices and availability retrieved through web search are not guaranteed to be current.
- Booking links and travel information should be verified through the relevant providers.
- Generated itineraries and budgets are AI-generated suggestions and estimates.
- External API availability and rate limits may affect system performance.
- The application does not guarantee actual flight or hotel reservations.

## 🚀 Future Improvements

- Integration of Model Context Protocol (MCP).
- Integration of dedicated flight and hotel booking APIs.
- Real-time hotel availability and pricing.
- Secure booking and reservation management.
- Improved multi-agent coordination and communication.
- Enhanced personalisation based on user preferences.
- Improved budget estimation and currency conversion.

## 👨‍💻 Author

**Gulam Kibria**

MSc Artificial Intelligence  
University of East London, United Kingdom

- **GitHub:** [Gulam-Kibria-GK](https://github.com/Gulam-Kibria-GK)
- **Project Repository:** [TripPilot AI – Multi-Agentic Travel Planner](https://github.com/Gulam-Kibria-GK/TripPilot-AI-Multi-Agentic-Travel-Planner)

## 📄 License

This project is developed for academic and educational purposes. A formal open-source licence can be added if the project is intended for public distribution and reuse.

---

**TripPilot AI – Making Travel Planning Smarter with Multi-Agentic AI.**
