# Welcome to the Travel-Django wiki!
This project is a production-ready travel itinerary planner specifically engineered for the Tamil Nadu region. It leverages a modern stack combining relational data integrity with local LLM intelligence.

## 🎯 Project Overview
Travel-Django is designed to solve the complexity of regional travel planning by integrating Real-time Weather Intelligence, Geospatial Mapping, and AI-Driven Recommendations.

Built with a focus on the SOLID and GRASP design patterns, the codebase is modular, making it easy to extend for other regions or integrate additional AI models.

## Core Tech Stack
* **Backend: **Django (Python) & PostgreSQL + SQLite.

* **AI Engine:** Phi 3.8 running locally via Ollama (NLP-based rule-driven fallback if model unreachable).

* **Frontend:** Bootstrap CSS & Leaflet.js (Interactive Maps).

* **Testing:** Playwright

* **DevOps: **Dockerized environment with GitLab CI/CD pipelines.

## 🏗️ System Architecture
The application is structured into four primary layers to ensure a separation of concerns:

* **The Intelligence Layer:** Handles communication with Ollama, applying custom hybrid rule-based guardrails to ensure output quality.

* **The Data Layer: ** A strict PostgreSQL schema managing the Package -> Circuit -> Place hierarchy.

* **The Service Layer:** Manages external integrations like the OpenMeteo API for weather updates.

* **The Presentation Layer:** A responsive UI designed for high-conversion booking flows.

## 🛠️ Quick Start
To get the project running locally:

### Clone the repository
`git clone https://github.com/AdityaShankar1/Travel-Django.git`

### Build the environment
`docker build -t travel-master .`

### Launch the application
`docker run -p 8000:8000 travel-master`
_Access the app at http://localhost:8000_

***


_This project was built with ❤️ for the travel industry, prioritizing data integrity and user experience._