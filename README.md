# Run odoo with docker compose (debug on vs code)

## Pre-requisites

-   Docker with Docker Compose V2
-   VS Code with the python extensions

## Steps

1. Clone this repo

```bash
git clone https://github.com/loops-ar/odoo_docker
```

2. Open the folder in VS Code

```bash
code odoo_docker
```

3. Start debugging (press F5)

## Runtime

- Odoo 20.0 Community (official Docker image).
- PostgreSQL 19, the latest stable major version (Odoo 20 supports PostgreSQL 16 or later).
- The development image enables debugpy on port 8888 for VS Code.

Start or rebuild the environment:

```bash
docker compose up -d --build
```

Open http://localhost:8069 to create a database, or press F5 to attach the debugger.
PostgreSQL must pass its health check before Odoo starts.
