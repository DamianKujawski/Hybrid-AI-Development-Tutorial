> **Important note before starting:** This is a *proof of concept*, not a production-certified security boundary. Use synthetic code exclusively until isolation checks have been completed on your machine.

## Prerequisites

Before you begin, make sure you have the following core tools installed:

| Tool | Role in This Tutorial | 
| ----- | ----- | 
| **Docker Engine 28+** or compatible **Docker Desktop** | Container execution and network isolation | 
| **Docker Compose v2** | Service orchestration and workspace configuration | 
| **Git** | Version control across isolated security zones | 
| **-** | Code editor | 

A few practical tips before getting started:

* Use **Linux containers**. On Windows, Docker Desktop with WSL 2 is the recommended starting point, while on Linux, Docker Engine and the Compose plugin are sufficient. Check Docker Desktop licensing requirements if you are using it in a company.

* The initial local model is `qwen3:8b` (approximately **5.2 GB** of model files, plus runtime memory). The template uses **CPU inference** by default-GPU acceleration requires additional configuration.

* On Linux, agent containers run using **UID/GID 1000**. Ensure this user can access the intended workspace directories without granting unrestricted permissions such as `chmod 777`.

Verify in your terminal that the tools are working properly:

```sh
docker version
docker compose version
git --version
```

## Step 1: Set Up the Workspace Structure

Create a dedicated root directory for your project and place the base infrastructure configuration (`compose.yaml`, `.env.example`, and the `infra/` directory) alongside separate subdirectories for each isolation zone (`frontend/`, `backend/`, `contracts/`, and `integration/`).

You can organize your project files inside those zones however you prefer-this setup does not enforce any specific application framework or internal folder layout. The only requirement is that the top-level directories expected by `compose.yaml` exist, along with an `AGENTS.md` (agent instructions) and `test.sh` (test entry point) inside each active workspace:

```text
hybrid-ai-workspace/
├── compose.yaml
├── .env.example
├── .gitignore
├── README.md
├── infra/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── smoke.py
│   └── start-local.sh
├── frontend/          # Approved frontend code (your own layout)
│   ├── AGENTS.md
│   └── test.sh
├── backend/           # Confidential backend code (your own layout)
│   ├── AGENTS.md
│   └── test.sh
├── contracts/         # Shared API specs, schemas, and fixtures
│   └── README.md
└── integration/       # Cross-component integration tests (your own layout)
    ├── AGENTS.md
    └── test.sh
```

> **Execution rule:** Run all subsequent `docker compose` commands from the root directory containing `compose.yaml`.

## Step 2: Understand the Architecture and Access Boundaries

Before building the images, review how roles and permissions are separated across services:

| Service | Role in the Environment | 
| ----- | ----- | 
| `ollama` | Private local model server | 
| `frontend-local` | Local AI (Aider) for frontend development and tests | 
| `frontend-cloud` | Cloud AI (Codex CLI, ChatGPT account) for approved frontend work | 
| `backend-local` | Local AI for confidential backend development and tests | 
| `integration-local` | Local AI for cross-component integration tests | 
| `model-download` | Separate online setup service for downloading models | 
| `cloud-login` | Separate service for authenticating your Codex account | 

Here is the access permission matrix for each agent:

| Resource | Frontend local | Frontend cloud | Backend local | Integration local | 
| ----- | ----- | ----- | ----- | ----- | 
| **Frontend** | Read / write | Read / write | No access | Read-only | 
| **Backend** | No access | No access | Read / write | Read-only | 
| **Approved API contracts** | Read-only | Read-only | Read-only | Read-only | 
| **Integration tests** | No access | No access | No access | Read / write | 
| **Local Ollama API** | Yes | No direct connection | Yes | Yes | 
| **External network** | Intended blocked | Allowed | Intended blocked | Intended blocked | 
| **Host Docker socket** | No mount | No mount | No mount | No mount | 

*Note: The frontend/backend split is an example security policy, not a claim that frontend code is always less sensitive.*

## Step 3: Validate Configuration and Build Docker Images

1. Validate the Compose file syntax:

```sh
docker compose config --quiet
```

2. Build the agent images (this step requires internet access to obtain base images and software dependencies):

```sh
docker compose build frontend-local frontend-cloud
```

3. The `backend-local` and `integration-local` services use the same local build definition. If Compose has not built their service images automatically, build them explicitly:

```sh
docker compose build backend-local integration-local
```

## Step 4: Download and Start the Local Model

1. *(Optional)* Copy `.env.example` to `.env` and set your desired `LOCAL_MODEL` value (the default is `qwen3:8b`). Do not store API keys or secrets in this file:

```dotenv
LOCAL_MODEL=qwen3:8b
```

2. Stop the `ollama` server if it is already running, download the model using the separate online setup container, and start the private server in the background:

```sh
docker compose stop ollama
docker compose --profile setup run --rm model-download
docker compose up -d ollama
```

3. Verify that the service is running and the model is installed:

```sh
docker compose ps
docker compose exec ollama ollama list
```

> **Important:** The model downloader does not mount application source code and must not be run concurrently with the normal Ollama server because they share the model volume. Repeat this setup sequence whenever you change `LOCAL_MODEL`. Also, avoid running an unrestricted `docker compose up`-always start only the specific service you need.

## Step 5: Verify Isolation Before Adding Real Code

Run the provided smoke checks (`smoke.py`) for each of the four agents:

```sh
docker compose run --rm frontend-local python3 /opt/smoke.py frontend-local
docker compose run --rm backend-local python3 /opt/smoke.py backend-local
docker compose run --rm integration-local python3 /opt/smoke.py integration-local
docker compose run --rm frontend-cloud python3 /opt/smoke.py frontend-cloud
```

Expected checks include workspace visibility, read-only mount flags, non-root execution, absence of the Docker socket, local model availability, and selected network connectivity checks.

* If any check fails, **stop and investigate** before introducing sensitive code.

* Passing these tests does not establish complete isolation. Independently validate firewall rules, DNS, access to the host and LAN, published ports, Docker Desktop behavior, and unauthorized mounts.

## Step 6: Prepare the Project Repositories

1. Prefer initializing independent Git repositories for the different security zones:

```sh
git init frontend
git init backend
git init integration
```

*(Alternatively, place clean copies of existing repositories in the appropriate directories. Do not mount an entire confidential monorepo into the cloud container. The frontend repository, including its Git history, must be approved for external processing.)*

2. Use `contracts/` exclusively for approved interface specifications such as OpenAPI schemas, shared data types, and synthetic fixtures.

3. Do not place secrets, customer data, confidential logs, backend dumps, private AI conversation histories, or links to restricted files in cloud-accessible directories. **`.gitignore` is not an access-control mechanism.**

## Step 7: Work with Local AI (Aider + Ollama)

Select the workspace service corresponding to the task you are working on:

```sh
# Frontend development using local AI
docker compose run --rm frontend-local

# Backend development using local AI
docker compose run --rm backend-local

# Cross-component integration testing using local AI
docker compose run --rm integration-local
```

Aider starts with the selected Ollama model and reads the workspace's `AGENTS.md` instructions. During your session, use `/add` to add relevant files and `/test` to run the configured test command.

Example prompt:

> Implement the requested functionality using test-driven development. Write tests for normal, edge and error cases. Run the tests and fix implementation errors without weakening existing assertions. Summarize the changes and test results.

Key things to keep in mind:

* Local conversation history is stored under `/tmp` and is discarded when the temporary container is removed, while application changes remain in the mounted workspace.

* API contracts are available at `/work/contracts`.

* Do not run multiple agents that edit the same workspace simultaneously.

## Step 8: Work with Cloud AI via Subscription (Codex CLI)

Cloud AI is available only in the approved frontend workspace in this version of the template.

1. Authenticate Codex CLI using your ChatGPT account (device authentication may need to be enabled in your account settings):

```sh
docker compose run --rm cloud-login
```

*Do not supply an API key if you intend to use subscription allowances rather than API billing. Subscription limits and account eligibility still apply.*

2. Start the cloud agent for the frontend:

```sh
docker compose run --rm frontend-cloud
```

The Codex state volume contains authentication information and session state-treat it as sensitive and do not share it with local agents or other projects. If Codex's built-in sandbox is incompatible with your Docker environment, investigate the configuration or use a separate virtual machine. Do not bypass the problem using `danger-full-access`, privileged containers, or host Docker socket mounts.

### Switching Between Local and Cloud AI

Exit the current agent completely before launching the service for your next task:

```sh
docker compose run --rm frontend-local
# Exit the local session before starting the cloud session.
docker compose run --rm frontend-cloud
```

Never transfer a confidential conversation, prompt, file, test result, or log to a cloud session. Starting a separate session does not sanitize files already saved in a shared workspace-review all cloud-accessible material before switching. Note that there is no automatic cloud fallback when local inference is unavailable.

## Step 9: Configure Automated Testing

Each application workspace contains two key files:

* `AGENTS.md`: instructions for the AI coding agent.

* `test.sh`: the application-specific test entry point.

The initial `test.sh` files deliberately exit with code `2` until a real test runner is configured, preventing false-positive test results.

Example `test.sh` for a Python application:

```sh
#!/bin/sh
set -eu
python3 -m pytest -q
```

Example `test.sh` for a Node.js application:

```sh
#!/bin/sh
set -eu
npm test
```

Node.js and Python are present in the base image, while application-specific packages (as well as .NET, Java, or Playwright) are not preinstalled-add them to the Docker image during a separate, controlled build step. Local agents cannot install dependencies from the internet during isolated execution, and the agent root filesystem is read-only (writable paths are limited to its permitted workspace and `/tmp`).

Aider is configured to run tests automatically after edits, while Codex receives instructions to run `sh test.sh` (which is not an enforced test gate). Always verify test results independently:

```sh
docker compose run --rm frontend-local sh test.sh
docker compose run --rm backend-local sh test.sh
docker compose run --rm integration-local sh test.sh
```

Before production use, introduce mandatory CI checks, independent tests, and human code review. Do not allow the agent to remove or weaken tests merely to obtain a passing result.

## Step 10: Reuse the Setup for New Projects and Clean Up

### Creating a New Project from This Setup

1. Create a new root project directory and copy over your base infrastructure files (`compose.yaml`, `.env.example`, `infra/`, and empty zone folders with `AGENTS.md` and `test.sh`).

2. Assign a unique Compose project name in `.env` (for example, `COMPOSE_PROJECT_NAME=project_alpha`), or consistently pass `-p project_alpha` to every Compose command.

3. Set the local model and configure application-specific dependencies.

4. Populate each workspace zone with your approved source code and contracts in whatever directory layout fits your stack.

5. Configure the test runners and repeat the isolation checks.

6. Choose the appropriate agent for each task.

By default, each Compose project has its own network, model volume, and Codex state volume.

### Stopping and Cleaning Up

To stop the project and remove its containers and networks while **preserving** downloaded models and login state:

```sh
docker compose down
```

To also delete the named volumes (downloaded models and Codex authentication/session state):

```sh
docker compose down -v
```

*(Neither command removes source directories mounted from the host.)*

## Security Checklist Before Working with Real Code

* Docker containers share a kernel with the host and are not equivalent to independent virtual machines-consider dedicated VMs or microVMs for stronger security boundaries.

* The private network uses `internal: true`, IPv4 gateway mode `isolated`, and disabled IPv6, while Ollama has no published ports and runs with `OLLAMA_NO_CLOUD=1`-verify these controls in your actual environment.

* The cloud network currently allows general outbound traffic (not restricted to OpenAI endpoints)-add controlled egress, host/LAN restrictions, DNS controls, and auditing before processing real company code.

* Agent containers run as non-root, drop Linux capabilities, use a read-only root filesystem, and do not mount the host Docker socket or home directory.

* Cloud-accessible source, Git history, contracts, prompts, and test outputs may be transmitted to an external provider-review the provider's data policies and your organization's classification rules.

* Always review generated code and scripts before executing them on the host; do not provide production credentials or connect agents to production databases.

* Base images and tool packages currently use floating versions-pin tested versions or digests, scan dependencies, and review licenses before deployment.

## Implementation Roadmap

| Phase | Deliverable | 
| ----- | ----- | 
| 1 | Install Docker, Git, and an editor; validate the workspace setup | 
| 2 | Build isolated development workspaces and verify access boundaries | 
| 3 | Run Ollama and Aider with a local model | 
| 4 | Authenticate Codex and verify approved cloud-only access | 
| 5 | Configure real test runners and test-driven agent instructions | 
| 6 | Harden network access, credentials, and session separation | 
| 7 | Add mandatory CI checks and reproducible project creation | 
| 8 | Optionally add a shared model server, additional providers, and a management UI | 


### Official Documentation

* Docker: https://docs.docker.com/

* Docker Compose: https://docs.docker.com/compose/

* Git: https://git-scm.com/doc

* VS Code: https://code.visualstudio.com/docs

* Ollama: https://ollama.com/

* Aider: https://aider.chat/

* Codex: https://developers.openai.com/codex/



---

**Author:** Damian Kujawski

---

**Author:** Damian Kujawski
