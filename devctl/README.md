# `devctl` Package Internals

Internal architecture of the `devctl` Python package, covering the Typer CLI entrypoint, command modules, local process orchestrator, TUI dashboard, and stack generators.

## Package Layout

| Subpackage | Responsibility |
| --- | --- |
| [`main.py`](main.py) | Typer CLI entrypoint registering `init`, `run`, `add`, `tui`, `dockerize`, `deploy`, and `ping`. |
| [`commands/`](commands/) | CLI command handlers (`init.py`, `run.py`, `add.py`, `deploy.py`, `docker.py`, `tui.py`). |
| [`orchestrator/`](orchestrator/) | Workspace detection (`scanner.py`), service execution (`runner.py`, `process_manager.py`), and template rendering (`config_builder.py`). |
| [`generators/`](generators/) | Stack scaffolders and Jinja2 templates for `spring`, `angular`, `react`, `vue`, `nextjs`, `svelte`, `nodejs`, `nestjs`, `fastapi`, `django`, `go_fiber`, `docker`, and `agent`. |
| [`tui/`](tui/) | Textual interactive dashboard (`app.py`, `app.tcss`). |
| [`utils/`](utils/) | Dependency checks (`dependencies.py`), `.env` loading (`env_loader.py`), and cross-platform helpers (`platform.py`). |

## Architecture Overview

```mermaid
graph TD
    CLI["CLI Entrypoint (main.py - Typer)"] --> Commands["commands/ (init, run, add, tui, docker, deploy)"]
    Commands --> Orchestrator["orchestrator/ (scanner, runner, process_manager, config_builder)"]
    Commands --> Generators["generators/ (Backend, Frontend, Docker, Agent)"]
    Commands --> TUI["tui/ (Textual Dashboard)"]

    Orchestrator --> Subprocess["Subprocess Management"]
    Orchestrator --> Docker["Docker Compose"]
```

## Runtime Flows

### Local Orchestration (`devctl run`)

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Scanner
    participant Runner
    participant Docker
    participant Subprocesses

    User->>CLI: devctl run
    CLI->>Scanner: detect_environment(".")
    Scanner-->>CLI: env_state
    CLI->>Runner: launch_dev_environment(env_state)

    alt Docker Compose found
        Runner->>Docker: docker compose up -d
        Docker-->>Runner: status ok
    end

    par Launch Backend
        Runner->>Subprocesses: Start backend process
    and Launch Frontend
        Runner->>Subprocesses: Start frontend dev server
    end

    User->>Runner: Ctrl+C (Interrupt)
    Runner->>Subprocesses: Terminate child processes
    alt Docker Compose found
        Runner->>Docker: docker compose down -v
    end
    Runner-->>User: Cleanup finished
```

### Cross-Stack Resource Scaffolding (`devctl add resource`)

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Scanner
    participant BackendGen as Backend Generator
    participant FrontendGen as Frontend Generator
    participant FileSystem

    User->>CLI: devctl add resource Product --fields "name:string,price:double"
    CLI->>Scanner: detect_environment(".")
    Scanner-->>CLI: env_state

    alt Backend detected
        CLI->>BackendGen: Generate resource slice
        BackendGen->>FileSystem: Write models, DTOs, services, controllers
    end

    alt Frontend detected
        CLI->>FrontendGen: Generate resource slice
        FrontendGen->>FileSystem: Write models, services, routes, components
    end
```

## Design Principles

- **Signature-based scanning**: `orchestrator/scanner.py` detects project layouts from marker files (`pom.xml`, `angular.json`, `package.json`, Docker Compose files) so commands work without manual config.
- **Parallel process management**: `orchestrator/runner.py` and `orchestrator/process_manager.py` run backend and frontend processes concurrently and clean up child processes on interrupt.
- **Surgical XML patching**: The Spring generator edits `pom.xml` with `xml.etree.ElementTree` to add dependencies while preserving existing user configuration.
- **Jinja2 templates**: Generators separate template files from Python scaffolding logic to keep stack templates maintainable.
