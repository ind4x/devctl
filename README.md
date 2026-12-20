# devctl

One CLI to scaffold, run, and containerize a full-stack workspace. `devctl` creates backends and frontends from eleven framework generators, adds matching resources to both layers at once, starts every service with prefixed logs, and writes Dockerfiles and a production compose file by scanning the project tree. It runs on Linux, macOS, and Windows.

## From Empty Folder to Running Stack

```bash
mkdir my-app && cd my-app
devctl init spring api --db postgres        # backend from start.spring.io
devctl init angular front                   # frontend
devctl add resource Product -f "name:string,price:double,quantity:int"
devctl run                                  # database + backend + frontend, one terminal
```

When you are ready to ship:

```bash
devctl dockerize       # multi-stage Dockerfile per detected service
devctl deploy          # global docker-compose-prod.yml
```

Every `devctl init <framework>` also refreshes `AGENTS.md`, `CLAUDE.md`, and `.cursorrules` with the workspace's services, ports, and conventions, so coding agents such as Claude Code, Cursor, and Copilot start with accurate context. Run `devctl init agent` to regenerate them on demand.

## Supported Stacks

| Layer | Options |
| :--- | :--- |
| Backend | Spring Boot, NestJS, Express (Node.js + TypeScript), FastAPI, Django REST Framework, Go (Fiber) |
| Frontend | Angular, Vue 3, React, Next.js, SvelteKit |
| Database | PostgreSQL, MySQL, MongoDB |

## Terminal Dashboard

`devctl tui` opens a multi-tab Textual dashboard with live CPU, RAM, and disk usage, per-service start/stop controls, and side-by-side log streams. The same screens expose the Docker tools, the resource generator, and the project initializer.

![Dashboard View](screenshots/tui_dashboard.png)

![Services Control View](screenshots/tui_services_control.png)

<details>
<summary>Docker tools, resource generator, and project initializer</summary>

![Docker Scaffolding](screenshots/tui_docker_tools.png)

![Add Resource Generator](screenshots/tui_add_resource.png)

![Init Project Generator](screenshots/tui_init_project.png)

</details>

## Install

Python 3.10 or later.

```bash
git clone https://github.com/ind4x/devctl.git
cd devctl
pip install -e .
devctl ping            # prints "pong" when the CLI is installed correctly
```

## Command Groups

| Command | What it does |
| :--- | :--- |
| `devctl init <framework> [name]` | Scaffold a project; `--db` selects the Spring Boot driver, `--port` sets a local port |
| `devctl add resource <Name> -f "field:type,..."` | Generate entity, DTO, controller, and service code across backend and frontend |
| `devctl run` | Detect databases, backends, and frontends and run them in parallel |
| `devctl dockerize [path]` | Write multi-stage Dockerfiles for all services |
| `devctl deploy [path]` | Write `docker-compose-prod.yml` covering all services |
| `devctl tui` | Launch the interactive dashboard |

Full options, field types, and TUI keybindings are in the [Commands Reference](COMMANDS.md).

## Further Reading

- [COMMANDS.md](COMMANDS.md): every command and flag.
- [ARCHITECTURE.md](ARCHITECTURE.md): package layout, generator design, and the orchestration pipeline.
- [CONTRIBUTING.md](CONTRIBUTING.md): development setup, tests (`pytest`), and code quality rules.
- [CHANGELOG.md](CHANGELOG.md): release history.

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah ([ind4x](https://github.com/ind4x))

## Collaborators

- [AnouarMohamed](https://github.com/AnouarMohamed)
