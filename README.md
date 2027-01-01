# Agentic Chatbot with LangGraph

An agentic AI chatbot built with **LangGraph, Google Gemini, Streamlit and Python**, containerized with Docker and deployed on **AWS EC2**. The project combines tool calling, conversational state, PDF retrieval and a GitHub Actions DevSecOps pipeline.

> **Project status:** The application was deployed and accessed through an EC2 public endpoint during testing. The 12-job CI pipeline completed successfully in the captured run (6m 10s, with an SBOM artifact). A later deployment attempt exposed an EC2 self-hosted-runner disk-space issue; that operational incident and its logs are documented below rather than presented as a successful deployment.

## Project links

- **GitHub repository:** https://github.com/sivanarasimhulu21/Agentic-chatbot-langgraph
- **Docker Hub image:** https://hub.docker.com/r/shimbu374/agentic-chatbot
- **GitHub Actions:** https://github.com/sivanarasimhulu21/Agentic-chatbot-langgraph/actions
- **Live application:** `http://<EC2-PUBLIC-IP>:8501` (replace with the current EC2 public IP while the instance is running)

## Architecture

```text
User
  |
  v
Streamlit chat interface
  |
  v
LangGraph conversation workflow
  |
  +--> Google Gemini (LLM)
  |
  +--> Tool execution
  |      +--> Tavily web search
  |      +--> Current weather (OpenWeather)
  |      +--> Stock quote (Alpha Vantage)
  |      +--> Calculator
  |      +--> PDF retrieval (FAISS + Gemini embeddings)
  |      +--> Human approval interrupt for simulated stock purchase
  |
  +--> SQLite checkpointing for conversation threads
  |
  v
Docker image --> Docker Hub --> AWS EC2
                         GitHub Actions CI/CD
```

## Application capabilities

- **Conversational interface:** Streamlit chat UI with separate conversation threads.
- **Agent orchestration:** LangGraph routes between the Gemini model and tool execution.
- **Web search:** Tavily search for information requiring current web research.
- **Weather lookup:** OpenWeather geocoding and current weather details.
- **Stock quote lookup:** Alpha Vantage quote retrieval.
- **Calculator:** Executes supported mathematical expressions.
- **PDF question answering:** Loads PDFs, splits text into chunks, creates Gemini embeddings, stores vectors in FAISS and retrieves relevant passages.
- **Human-in-the-loop flow:** A simulated stock-purchase action pauses for an explicit yes/no decision before continuing.
- **Conversation persistence:** LangGraph SQLite checkpointing stores conversation state and supports reopening prior threads.

## Technology stack

| Area | Technologies |
|---|---|
| Language | Python 3.11 |
| AI model | Google Gemini (`gemini-3.5-flash-lite`) |
| Agent orchestration | LangGraph |
| LLM integration | LangChain, `langchain-google-genai` |
| Frontend | Streamlit |
| Search | Tavily |
| Weather | OpenWeather API |
| Stock data | Alpha Vantage API |
| PDF / RAG | PyPDF, LangChain text splitters, Gemini embeddings, FAISS CPU |
| Conversation persistence | SQLite, LangGraph SQLite checkpointer |
| Containerization | Docker |
| Image registry | Docker Hub |
| Cloud | AWS EC2 (Ubuntu) |
| CI/CD and automation | GitHub Actions, self-hosted EC2 runner |
| Security / quality | Ruff, Hadolint, Trivy |
| Software supply-chain artifact | CycloneDX SBOM |

## DevSecOps pipeline: 12 separate jobs

The workflow is defined in `.github/workflows/cicd.yaml`. Each numbered stage is a separate GitHub Actions job connected through job dependencies, so the workflow graph displays the stages individually.

| # | Job | Purpose |
|---:|---|---|
| 01 | Source Code Checkout | Retrieves the repository source. |
| 02 | Python Environment Setup | Sets up the Python 3.11 CI environment. |
| 03 | Dependency Installation | Installs the pinned project dependencies. |
| 04 | Python Syntax Validation | Compiles the application modules to detect syntax errors. |
| 05 | Python Code Quality Analysis | Runs Ruff checks for critical Python errors. |
| 06 | Dependency Compatibility Check | Runs `pip check` to detect incompatible installed packages. |
| 07 | Dockerfile Linting | Checks Dockerfile quality with Hadolint. |
| 08 | Filesystem Vulnerability Scan | Scans repository dependencies and files with Trivy. |
| 09 | Docker Build and Image Publishing | Builds the container and pushes a commit-SHA-tagged image to Docker Hub. |
| 10 | Docker Image Vulnerability Scan | Scans the published container image with Trivy. |
| 11 | Software Bill of Materials | Generates a CycloneDX SBOM and uploads it as a workflow artifact. |
| 12 | AWS EC2 Deployment and Health Check | Uses the self-hosted runner to pull and start the image, then checks Streamlit health. |

**Security-scan note:** The current Trivy jobs are configured to report HIGH and CRITICAL findings without failing the pipeline (`exit-code: 0`). A green scan therefore means the scan completed, not that the image has zero vulnerabilities. Review the scan output and introduce a blocking policy deliberately.

## Deployment flow

1. A change is pushed to `main`.
2. GitHub Actions runs the 12 dependent CI jobs.
3. The Docker image is tagged with the Git commit SHA and pushed to Docker Hub.
4. The EC2 self-hosted runner executes the deployment job.
5. The runner pulls the commit-specific image.
6. The existing `agentic-chatbot` container is replaced and started with the EC2-hosted environment file.
7. The workflow checks the Streamlit health endpoint at `/_stcore/health`.
8. The deployment script attempts to restore the previously running image if the new container fails its health check.

The EC2 deployment runner must be online for Job 12. The EC2 instance must have Docker installed, access to the Docker daemon, and `/home/ubuntu/.env` available.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/sivanarasimhulu21/Agentic-chatbot-langgraph.git
cd Agentic-chatbot-langgraph
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file using `.env.example` as a reference. Add only the API keys required for the tools you intend to use.

Typical variables used by the application:

```dotenv
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
```

Never commit `.env`, API keys, access tokens or other credentials to Git.

### 5. Start the application

```bash
streamlit run app.py
```

Open `http://localhost:8501`.

## Run with Docker

Pull the published image:

```bash
docker pull shimbu374/agentic-chatbot:latest
```

Run the container after creating a secure environment file:

```bash
docker run -d \
  --name agentic-chatbot \
  --restart unless-stopped \
  -p 8501:8501 \
  --env-file .env \
  shimbu374/agentic-chatbot:latest
```

Open `http://localhost:8501`.

To view container status and logs:

```bash
docker ps
docker logs --tail 100 agentic-chatbot
```

To stop and remove the container:

```bash
docker rm -f agentic-chatbot
```

## GitHub Actions configuration

Configure these repository Actions secrets:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

The EC2 runner uses the environment file stored on the instance (`/home/ubuntu/.env`) for application runtime configuration. Do not place API keys in the workflow YAML or commit them to the repository.

## Engineering challenges and lessons learned

This project involved debugging both application behaviour and the deployment environment. The following are issues encountered during implementation and the practical lessons from them.

### 1. Frontend response rendering

- **Observed:** Some Gemini responses were rendered as raw content-block structures instead of readable assistant text.
- **Investigation:** The model response could contain a list of content blocks rather than a plain string.
- **Change:** Added response-content extraction logic in the Streamlit layer to render text blocks cleanly.
- **Lesson:** LLM integrations need explicit handling for different response-content formats, not just string responses.

### 2. Tool and backend response handling

- **Observed:** Tool calls and tool results did not always appear in the UI in the same format as ordinary assistant messages.
- **Investigation:** The LangGraph stream includes different message types, including assistant and tool messages.
- **Change:** Separated tool-status handling from assistant-text rendering and handled the final response content explicitly.
- **Lesson:** Frontend rendering should distinguish model messages, tool execution events and structured tool outputs.

### 3. Dependency and action-version compatibility

- **Observed:** CI runs exposed unavailable action references and runtime deprecation warnings.
- **Change:** Updated workflow action references and added dependency consistency checks with `pip check`.
- **Lesson:** Pin and periodically review dependencies and GitHub Actions versions; a workflow can fail before application code is even executed.

### 4. Self-hosted runner connectivity

- **Observed:** Deployment could not proceed when the EC2 self-hosted runner was offline or disconnected.
- **Operational lesson:** A self-hosted runner is part of the deployment infrastructure and must be monitored independently from the application and GitHub-hosted CI jobs.

### 5. Docker image storage management

- **Observed:** Old and unused Docker images accumulated on the EC2 host and consumed disk space.
- **Operational response:** Inspected Docker images and containers, removed unneeded resources, and re-ran the deployment.
- **Lesson:** Container lifecycle management and disk monitoring are important parts of operating a small EC2 host.

### 6. EC2 runner disk exhaustion

- **Observed:** A deployment run failed with `No space left on device` while the GitHub Actions self-hosted runner was writing a diagnostic log under `/home/ubuntu/_diag/`.
- **Impact:** The runner could not complete its job logging, even though the preceding CI jobs had passed.
- **Lesson:** Monitor filesystem usage, Docker storage and runner diagnostic logs. A successful build does not guarantee that the deployment host has enough free disk space.

These incidents helped distinguish application-level defects from CI configuration problems and infrastructure-capacity problems.

## Evidence and project screenshots

The screenshots below document the application, Docker image publishing, CI pipeline and a real EC2 runner disk-space incident.

### Application and response handling

![Initial frontend response rendering issue](screenshots/01-frontend-initial-response-issue.webp)

![Tool response debugging](screenshots/02-tool-response-debugging.webp)

![Deployed chatbot running on EC2](screenshots/04-live-ec2-chatbot.webp)

### Docker image publishing

![Docker Hub image push from local terminal](screenshots/03-docker-hub-image-push.webp)

### GitHub Actions pipeline

![12 separate GitHub Actions jobs completed successfully, with SBOM artifact](screenshots/05-github-actions-12-stage-success.webp)

![GitHub Actions workflow run history](06-github-actions-workflow-runs.webp)

### EC2 runner storage incident

![Self-hosted runner failed because the EC2 filesystem had no space left](screenshots/07-ec2-runner-disk-space-incident.webp)

## Repository structure

```text
Agentic-chatbot-langgraph/
├── .github/
│   └── workflows/
│       └── cicd.yaml
├── app.py
├── backend.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
├── chatbot.db
├── LICENSE
└── README.md
```

The `docs/screenshots/` folder contains the project evidence referenced above. Add that folder when uploading the screenshots to the repository.

## Future improvements

- Add automated unit and integration tests for graph routing and tool behaviour.
- Add a disk-space preflight check and safe Docker cleanup policy on EC2.
- Add runner availability monitoring and clearer deployment alerts.
- Enforce a vulnerability threshold after reviewing Trivy findings.
- Add deployment verification from outside the EC2 host.
- Consider HTTPS and a managed reverse proxy for a production-facing endpoint.

## Author

**C Siva Narasimhulu**

Aspiring DevOps & Cloud Engineer

- GitHub: https://github.com/sivanarasimhulu21

---

Built to learn by implementing, debugging, deploying and improving an end-to-end AI application delivery workflow.
