# 🤖 Claude Code AI-Driven Development Template
### ☕ Spring Boot 3 · ☕ Java 21 · 🏗️ Maven · 🐘 PostgreSQL · 🛍️ Products CRUD API

This repository is a **zero-source-code starting point** for experiencing AI-Driven Development with Claude Code. The application source is generated entirely by Claude — you provide the intent, Claude writes the code.

Open this repo in Claude Code, run eight slash commands, and you have a production-ready Spring Boot CRUD API with tests, documentation, and a GitHub PR — without writing a single line of Java yourself.

---

## 💡 What is AI-Driven Development?

Traditional development: you write code, you run tools.
AI-Driven Development: Claude writes code and runs tools on your behalf, guided by intent you express in natural language.

This template ships with every Claude Code asset pre-wired:
- 📄 **CLAUDE.md** gives Claude persistent project context (domain model, conventions, package layout)
- ⚡ **Slash commands** let you trigger complete workflows with a single line
- 🤝 **Agents** give Claude specialised roles (tester, security auditor, tech writer, PR author)
- 🔌 **MCP server** connects Claude directly to the running PostgreSQL database
- 🪝 **Hooks** give you automatic feedback whenever code is written or a session ends

---

## ✅ Prerequisites

Install these before starting:

| Tool | Minimum version | Install |
|---|---|---|
| 🤖 Claude Code CLI | latest | `npm install -g @anthropic-ai/claude-code` |
| ☕ Java | 21 (LTS) | `brew install --cask temurin@21` or [Adoptium](https://adoptium.net) |
| 🏗️ Maven | 3.9+ | `brew install maven` |
| 🐳 Docker Desktop | 4.x | [docker.com](https://www.docker.com/products/docker-desktop/) |
| 🟢 Node.js | 18+ | `brew install node` (needed for MCP server) |
| 🐙 gh CLI | 2.x | `brew install gh` (needed for `/create-pr`) |
| 📦 Git | any | pre-installed on macOS |

Verify everything is installed:

```bash
claude --version
java --version
mvn --version
docker --version
node --version
gh --version
git --version
```

---

## 📦 Claude Code Assets in This Repo

### 📄 CLAUDE.md

Loaded automatically into every Claude session. Contains:
- Full domain model (Product entity, all fields and constraints)
- Package layout and naming conventions
- Dependency list with versions
- Testing rules (Testcontainers, ≥80% coverage, no DB mocks)
- Index of all commands and agents

### ⚙️ .claude/settings.json

Pre-configures:
- 🔐 **Permissions** — allow-lists common commands (`mvn`, `docker`, `git`, `gh`) so Claude can run them without prompting you each time
- 🪝 **Hooks** — prints a reminder after every Java file is written and a summary when the session ends
- 🔌 **MCP server** — connects Claude to your local PostgreSQL container (start it first with Docker)

### ⚡ Slash Commands

Type these directly in the Claude Code prompt:

| Command | What happens |
|---|---|
| ⚡ `/scaffold` | Claude writes the entire Spring Boot application: entity, repository, service, controller, DTOs, exception handling, OpenAPI config, Flyway migration, Docker Compose, `.gitignore`, and tests |
| 🏗️ `/build` | Claude runs `mvn clean install -DskipTests` and reports pass/fail with error details |
| ▶️ `/run` | Claude starts the PostgreSQL container and the Spring Boot app; reports the Swagger UI URL |
| 🧪 `/test` | Claude runs `mvn test`, generates a JaCoCo report, and shows coverage % per class |
| 🔒 `/security-check` | Claude invokes the security-agent to scan dependencies (OWASP) and audit the code for injection, hardcoded secrets, and validation gaps |
| 📝 `/generate-docs` | Claude invokes the doc-agent to add Javadoc, verify OpenAPI annotations, and write `docs/API.md` |
| 🚀 `/create-pr` | Claude invokes the pr-agent to stage, commit, push, and open a GitHub PR with a structured description |

### 🤝 Agents

Agents are specialised Claude personas invoked by commands or directly:

| Agent | Invoked by | What it does |
|---|---|---|
| 🧪 `test-agent` | `/test` or directly | Runs tests, reads JaCoCo XML, identifies coverage gaps, writes missing tests |
| 🔒 `security-agent` | `/security-check` | OWASP dep-check, SQL injection review, input validation audit, secrets scan |
| 📝 `doc-agent` | `/generate-docs` | Javadoc on all public surfaces, OpenAPI annotation verification, `docs/API.md` |
| 🚀 `pr-agent` | `/create-pr` | Diff summary, structured PR body, `gh pr create` |

You can also invoke agents directly with natural language, for example:

```
Use the test-agent to investigate why ProductControllerIT is failing.
Use the security-agent to check if there are any hardcoded credentials.
```

### 🔌 MCP Server (postgres)

Once the database container is running, Claude can query it directly. This lets you ask:

```
What does the products table look like right now?
Insert three sample products for testing.
Show me all products where price is greater than 50.
```

Claude will use the MCP server to execute queries without you needing to open a database client.

---

## 🗺️ Step-by-Step Walkthrough

Follow these steps in order. Each step is a single command in the Claude Code prompt.

### Step 1 — 📥 Clone and open

```bash
git clone <this-repo-url>
cd claude-code
claude
```

Claude Code opens. You will see the prompt `>`. The `CLAUDE.md` file is loaded automatically — Claude already knows the full project context.

---

### Step 2 — ⚡ Scaffold the application

In the Claude Code prompt, type:

```
/scaffold
```

Claude will generate 18 files: the full Spring Boot application. This takes about 2–3 minutes. Watch as each file is written.

When complete, you will see:

```
Scaffold complete. Run /build to run the full build, or /run to start the app.
```

Your directory now contains a complete Spring Boot project.

---

### Step 3 — 🏗️ Build

```
/build
```

Claude runs `mvn clean install -DskipTests`. Expected output:

```
BUILD RESULT
============
Status:  SUCCESS ✅
JAR:     target/products-api-0.0.1-SNAPSHOT.jar
```

If there are compilation errors, Claude will show them and suggest fixes.

---

### Step 4 — ▶️ Start the application

Make sure Docker Desktop is running, then:

```
/run
```

Claude starts the PostgreSQL container, waits for it to become healthy, then runs the Spring Boot app. When you see:

```
APP RUNNING 🟢
===========
Application:  http://localhost:8080
Swagger UI:   http://localhost:8080/swagger-ui.html
```

Open `http://localhost:8080/swagger-ui.html` in your browser to explore the live API.

> 💡 Press `Ctrl+C` in the terminal to stop the Spring Boot process. Then run `docker-compose down` to stop the database.

---

### Step 5 — 🧪 Run the tests

In a new Claude Code session (or after stopping the app):

```
/test
```

Claude runs the full test suite including Testcontainers integration tests. Expected output:

```
TEST RESULTS ✅
============
Tests run: 14  |  Passed: 14  |  Failed: 0

COVERAGE
========
Line coverage:    87%  (target: ≥80%)  PASS ✅
```

If any tests fail or coverage is below 80%, Claude will identify the gaps and offer to write additional tests.

---

### Step 6 — 🔒 Security audit

```
/security-check
```

Claude invokes the security-agent which:
1. 🔍 Runs the OWASP Dependency Check plugin
2. 🛡️ Reviews controllers for input validation
3. 🔑 Scans for hardcoded credentials
4. 🚨 Checks for information disclosure in error responses

Findings are ranked 🔴 CRITICAL / 🟠 HIGH / 🟡 MEDIUM / 🟢 LOW. Claude will offer to fix any HIGH+ findings.

---

### Step 7 — 📝 Generate documentation

```
/generate-docs
```

Claude invokes the doc-agent which:
1. 📚 Adds Javadoc to all public classes and methods
2. 🔍 Verifies OpenAPI annotations on the controller
3. 📄 Writes `docs/API.md` with the complete endpoint reference

After this step, the live Swagger UI (`/swagger-ui.html`) will show full descriptions for every endpoint.

---

### Step 8 — 🚀 Create a Pull Request

First, create a feature branch:

```bash
git init
git add .
git commit -m "chore: initial scaffold"
git checkout -b feature/products-crud-api
```

Make sure `gh` is authenticated:

```bash
gh auth login
```

Then in Claude Code:

```
/create-pr
```

Claude invokes the pr-agent which summarises the diff, writes a structured PR description, and runs `gh pr create`. You get back a PR URL.

---

## 📂 What Gets Generated

After `/scaffold`, your project looks like this:

```
.
├── 📄 pom.xml
├── 🐳 docker-compose.yml
├── 🚫 .gitignore
├── 📁 docs/
│   └── 📄 API.md                        (written by /generate-docs)
└── 📁 src/
    ├── main/
    │   ├── java/com/example/products/
    │   │   ├── ☕ ProductsApplication.java
    │   │   ├── config/OpenApiConfig.java
    │   │   ├── controller/ProductController.java
    │   │   ├── dto/
    │   │   │   ├── ProductRequest.java
    │   │   │   └── ProductResponse.java
    │   │   ├── entity/Product.java
    │   │   ├── exception/
    │   │   │   ├── GlobalExceptionHandler.java
    │   │   │   └── ProductNotFoundException.java
    │   │   ├── mapper/ProductMapper.java
    │   │   ├── repository/ProductRepository.java
    │   │   └── service/ProductService.java
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/
    │           └── V1__create_products_table.sql
    └── test/
        └── java/com/example/products/
            ├── unit/ProductServiceTest.java
            └── integration/ProductControllerIT.java
```

### 🌐 API Endpoints

| Method | Path | Description | Status |
|---|---|---|---|
| 🟢 `GET` | `/api/v1/products` | List all products (paginated) | `200` |
| 🟢 `GET` | `/api/v1/products/{id}` | Get product by ID | `200` |
| 🔵 `POST` | `/api/v1/products` | Create a new product | `201` |
| 🟡 `PUT` | `/api/v1/products/{id}` | Replace a product | `200` |
| 🔴 `DELETE` | `/api/v1/products/{id}` | Delete a product | `204` |

> Query parameters for `GET /api/v1/products`: `page`, `size`, `sort` (Spring Data pageable convention).

---

## 🏛️ How the Claude Assets Work Together

```
 🧑 You type a slash command
         │
         ▼
 📄 .claude/commands/<name>.md   ← Claude reads this as its instruction set
         │
         ├── 🖥️  runs Bash commands (mvn, docker, git, gh)
         │
         └── 🤝 invokes an agent (for complex specialised work)
                    │
                    ▼
           📄 .claude/agents/<name>.md  ← Agent reads this as its system prompt
                    │
                    ├── 👀 reads source files
                    ├── 🛠️  runs tools
                    └── ✍️  writes files / reports findings

 Throughout every session:
   📄 CLAUDE.md              ← always loaded, gives Claude full project context
   ⚙️  .claude/settings.json  ← 🔐 permissions · 🪝 hooks · 🔌 MCP servers
```

---

## 🛠️ Customising This Template

### ➕ Add a new entity (e.g. Orders)

Ask Claude directly:

```
Following the same patterns used for Product, create a complete Order entity with
OrderItem line items, repository, service, controller, DTOs, and a Flyway migration V2.
Include unit tests and integration tests.
```

Claude knows the conventions from `CLAUDE.md` and will apply them consistently.

### 🤝 Add a new agent

Create `.claude/agents/my-agent.md`:

```markdown
---
name: my-agent
description: One-line description of what this agent does.
---

You are the My Agent for...
[system prompt describing the agent's role and steps]
```

Then invoke it with: `use the my-agent to ...`

### ⚡ Add a new slash command

Create `.claude/commands/my-command.md` with instructions for Claude to follow. It becomes available as `/my-command` immediately.

### 🔌 Add a new MCP server

Add an entry to `.claude/settings.json` under `mcpServers`. Browse available MCP servers at the [MCP server registry](https://modelcontextprotocol.io/servers).

---

## 🔧 Troubleshooting

**⚠️ `/scaffold` produces files but `/build` fails with compilation errors**
Claude sometimes gets a detail wrong on the first try. Tell it: "Fix the compilation error in `<ClassName>.java`" and it will read the error and repair it.

**🐘 PostgreSQL container fails to start**
Run `docker logs products-postgres` and paste the output to Claude. It will diagnose and fix the issue.

**🐳 Testcontainers tests fail with "Cannot connect to Ryuk"**
Make sure Docker Desktop is running and that "Allow the default Docker socket to be used" is enabled in Docker Desktop > Settings > Advanced.

**🐙 `/create-pr` says "not authenticated"**
Run `gh auth login` in your terminal (outside Claude Code), then re-run `/create-pr`.

**🔌 MCP postgres server not connecting**
The database container must be running before Claude can use it. Run `docker-compose up -d` first.

---

## 📜 License

MIT — use this template freely as a starting point for your own AI-Driven Development projects.
