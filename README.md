# **🧠 InsightWorker — Python Analytics Microservice**

InsightWorker is a Python‑based analytics microservice designed to run background tasks, process habit data, and generate insights for HabitForge.  
It demonstrates microservice architecture, asynchronous processing, message queues, and Python integration within a .NET ecosystem.

This project is part of my full‑stack engineering portfolio and showcases:

- Python scripting and data processing  
- Queue‑driven microservice design  
- Integration with a .NET API  
- Background task execution  
- Clean, modular architecture  
- CI/CD and production‑ready structure  

---

# **📌 Features (Planned & In Progress)**

### ✔️ Core Features
- Scheduled or triggered background tasks  
- Data ingestion from HabitForge  
- Insight generation (streaks, trends, scoring)  
- Results published back to the .NET API  

---

# **📨 Messaging & Integration**

- Queue‑based communication (RabbitMQ or Azure Service Bus)  
- Event‑driven processing  
- JSON‑based message contracts  
- Retry logic and error handling  
- Secure API communication with HabitForge  

---

# **📊 Analytics Engine**

- Habit completion trend analysis  
- Streak calculations  
- Behaviour scoring  
- Predictive insights (future enhancement)  
- Aggregated summaries for dashboards  

---

# **🛠 Engineering Focus**

- Clean, modular Python architecture  
- Separation of concerns (workers, services, adapters)  
- Config‑driven behaviour  
- Logging and observability  
- Unit tests for core logic  
- CI pipeline (GitHub Actions)  
- Docker support (planned)  

---

# **🧱 Project Structure**

```
insightworker/
├── src/            # Core Python modules and services
├── workers/        # Background worker scripts
├── queue/          # Queue adapters (RabbitMQ, Azure Service Bus)
├── docs/           # Architecture notes, diagrams, decisions
│
├── .editorconfig
├── .gitignore
├── README.md
│
└── .github/
└── workflows/
└── ci.yml
```


This structure keeps workers, services, and integration layers cleanly separated.

---

# **🧭 Roadmap**

## **Phase 1 — Foundations**
- Python project setup  
- Core folder structure  
- Basic worker loop  
- Logging + configuration  

## **Phase 2 — Queue Integration**
- Connect to RabbitMQ or Azure Service Bus  
- Define message contracts  
- Implement consumer + publisher  
- Error handling + retries  

## **Phase 3 — Analytics Engine**
- Trend calculations  
- Streak logic  
- Insight scoring  
- Data models  

## **Phase 4 — Integration with HabitForge**
- API communication  
- Insight publishing  
- Dashboard data endpoints  

## **Phase 5 — Polish & Deployment**
- CI/CD pipeline  
- Docker support  
- Monitoring + metrics  
- Documentation & diagrams  

---

# **🧪 Tech Stack**

## **Core**
- Python  
- AsyncIO (optional)  
- Pydantic (for message models)  
- Requests / HTTPX (API communication)  

## **Messaging**
- RabbitMQ  
- Azure Service Bus  
- JSON message contracts  

## **Tooling**
- GitHub Actions  
- Docker (planned)  
- .editorconfig  
- Logging (structlog or Python logging)  

---

# **🗺 Why InsightWorker Exists**

InsightWorker brings analytics and background processing to HabitForge.  
It demonstrates:

- Polyglot engineering (Python + .NET)  
- Microservice architecture  
- Queue‑driven communication  
- Real‑world background processing  
- Clean, testable design  

It forms the analytics backbone of the HabitForge ecosystem.

---

# **📎 Related Projects**

- HabitForge — Full‑stack habit tracking app  
- TaskFlow Engine — C# workflow automation engine  
- KanbanCraft — Vue drag‑and‑drop Kanban board  
- Project Template — Base structure for all full‑stack projects  
