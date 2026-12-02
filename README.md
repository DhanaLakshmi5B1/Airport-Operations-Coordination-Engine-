# ✈️ Airport Operations Coordination Engine (AOCE)

### AI-Powered Airport Operations and Decision Support Platform

Airport Operations Coordination Engine (AOCE) is a full-stack application designed to support airport operational monitoring, flight disruption analysis, resource coordination and decision-making. The platform integrates a React frontend, FastAPI backend, multi-agent architecture, machine learning components and rule-based validation to provide structured operational insights.

**Project Status:** Integrated academic project implementation with backend and frontend modules. Operational deployment requires appropriate configuration, authoritative aviation data and further validation.

## Project Objectives

- Monitor airport flight operations and available weather information.
- Identify flight delays and potential operational risks.
- Analyze operational conditions using AI-assisted workflows.
- Coordinate airport gates, staff and other resources.
- Generate structured recommendations for affected flights.
- Support human review and approval of proposed operational actions.
- Maintain operational records and decision history.

## Key Features

| Module | Functionality |
|---|---|
| Airport Operations Dashboard | Airport overview, flight status and operational indicators |
| Flight Operations | Flight monitoring and operational information |
| Weather Monitoring | Weather information and disruption risk screening |
| Delay Prediction | Machine learning-based flight delay analysis when configured |
| AI Decision Support | Structured operational analysis and recommendations |
| Resource Management | Gate and staff availability assessment |
| Staff Allocation | Staff records and allocation management |
| Research Agent | Flight and aviation information retrieval |
| Analysis Agent | Operational analysis and delay-risk assessment |
| Planning Agent | Mitigation planning and recommendation generation |
| Decision Agent | Combines findings into structured decision support |
| Action Proposals | Generates proposals for human review |
| User Management | User authentication and role-based access |
| Agent Monitoring | Workflow and agent execution monitoring |

## Multi-Agent Architecture

| Agent | Responsibility |
|---|---|
| Research Agent | Collects available flight, aviation and weather information |
| Analysis Agent | Analyzes operational information and supports delay prediction |
| Resource Agent | Evaluates recorded gate, staff and resource constraints |
| Planning Agent | Generates structured mitigation recommendations |
| Decision Agent | Combines operational findings into decision support |
| Action Proposal Generator | Creates supported action proposals for review |

The application uses AI-assisted processing along with deterministic rules and fallback mechanisms. AI-generated recommendations are advisory and do not represent official airport operational instructions.

## System Architecture

```mermaid
flowchart TD
    UI[React Frontend] --> API[FastAPI Backend]
    API --> AUTH[Authentication]
    API --> WF[Workflow Orchestration]

    WF --> R[Research Agent]
    R --> A[Analysis Agent]
    R --> RES[Resource Agent]
    R --> RULE[Operational Rule Engine]

    A --> P[Planning Agent]
    RES --> P
    RULE --> P

    P --> D[Decision Agent]
    D --> G[Action Proposal Generator]
    G --> H[Human Review]

    API --> DB[(SQLite Database)]
    H --> DB
```

## Operational Workflow

1. User signs in to the application.
2. User accesses the airport operations dashboard.
3. Flight and weather information is reviewed.
4. The user selects affected flights and provides operational details.
5. The research agent retrieves available supporting information.
6. Analysis and resource agents evaluate the available evidence.
7. The planning agent generates mitigation recommendations.
8. The decision agent prepares structured decision results.
9. Action proposals are generated for supported recommendations.
10. Authorized users review and approve or reject proposals.

Approval of a proposal does not automatically execute an airport operation or change a real flight, gate or staff assignment.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite, CSS |
| Backend | Python, FastAPI, Uvicorn |
| AI and Agents | Google Gemini, LangChain, LangGraph |
| Machine Learning | Python, scikit-learn, LightGBM, joblib |
| Database | SQLite, SQLAlchemy |
| Authentication | JWT, role-based access control |
| Aviation Data | Cirium, OpenSky Network |
| Weather Data | Open-Meteo |
| Testing | Pytest, frontend tests, Playwright |
| Development Tools | Git, GitHub, Visual Studio Code, PowerShell |

## Project Structure

```text
Airport-Operations-Coordination-Engine-/
│
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   ├── api/
│   │   ├── core/
│   │   ├── database/
│   │   ├── delay_model/
│   │   ├── research_agent/
│   │   ├── resource_agent/
│   │   ├── rule_engine/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── package-lock.json
│
├── AOCE_FINAL_TEST_REPORT.md
└── README.md
```

This is a simplified overview of the project structure.

## Installation and Setup

### Prerequisites

- Python 3.11 or a compatible version.
- Node.js and npm.
- Git.
- API credentials for external services when required.

### 1. Clone the Repository

```powershell
git clone https://github.com/DhanaLakshmi5B1/Airport-Operations-Coordination-Engine-.git
cd Airport-Operations-Coordination-Engine-
```

### 2. Backend Setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Configure the required environment variables and API credentials using the backend configuration.

Start the backend:

```powershell
python -m uvicorn app.main:app --reload
```

Backend URL: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Frontend Setup

Open another terminal from the repository root:

```powershell
cd frontend
npm ci
npm run dev
```

Open the local URL provided by Vite, normally:

`http://localhost:5173`

### 4. Frontend Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run lint` | Run lint checks |
| `npm run preview` | Preview production build |
| `npm test` | Run Node.js tests |
| `npm run test:e2e` | Run Playwright end-to-end tests |

## Testing

Backend tests:

```powershell
cd backend
python -m pytest -q
```

Frontend production build:

```powershell
cd frontend
npm run build
```

Frontend end-to-end tests:

```powershell
npm run test:e2e
```

Refer to `AOCE_FINAL_TEST_REPORT.md` for the recorded integration test results and validation limitations.

## Security and Operational Limitations

- API credentials and secret keys must be stored in environment variables.
- AI-generated recommendations require human review.
- External data availability depends on provider access and configuration.
- Machine learning predictions require compatible model artifacts and configuration.
- Missing data must not be treated as confirmed operational availability.
- The application is an academic decision-support platform, not a certified aviation control system.
- Real-world operational use requires authoritative aviation data, security review and appropriate validation.

## Future Enhancements

- Additional aviation data integrations.
- Improved flight-delay prediction and model validation.
- Advanced gate and staff scheduling.
- Enhanced operational analytics and reporting.
- Expanded automated testing.
- Deployment and production-readiness improvements.

## Repository

[Airport Operations Coordination Engine – GitHub](https://github.com/DhanaLakshmi5B1/Airport-Operations-Coordination-Engine-)

Developed as a collaborative academic internship
