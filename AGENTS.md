# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **SQL Server data warehouse** project (Medallion architecture:
`bronze` / `silver` / `gold` schemas). There is no application server, package
manager, or build step — the "application" is a set of SQL scripts in `scripts/`
executed against Microsoft SQL Server. Testing/lint/build in the traditional
sense do not apply; the `tests/` folder only contains placeholder files.

### Engine: SQL Server via Docker

SQL Server runs in a Docker container. Docker and the
`mcr.microsoft.com/mssql/server:2022-latest` image are already installed in the
VM snapshot, so they do NOT need reinstalling. Only the Docker daemon and the
container need to be (re)started each session — this is why they live here and
not in the startup update script.

Start the daemon and container (idempotent):

```bash
# 1. Start the Docker daemon if it is not already running
pgrep dockerd >/dev/null || sudo dockerd >/tmp/dockerd.log 2>&1 &

# 2. Start the SQL Server container (created with --restart unless-stopped,
#    so it usually auto-starts once dockerd is up; otherwise start it)
sudo docker start mssql 2>/dev/null || sudo docker run -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=DevPassw0rd!" -p 1433:1433 --name mssql \
  --restart unless-stopped -d mcr.microsoft.com/mssql/server:2022-latest
```

Notes:
- Local dev-only SA credentials: user `sa`, password `DevPassw0rd!` (not a
  secret — a throwaway local container password).
- After starting, wait ~15-20s for recovery before connecting.
- `sqlcmd` is NOT installed on the host; use the copy bundled in the container at
  `/opt/mssql-tools18/bin/sqlcmd`. It requires `-C` (trust self-signed cert).

### Running the project scripts

```bash
# Create the DataWarehouse database + bronze/silver/gold schemas
sudo docker exec -i mssql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa \
  -P 'DevPassw0rd!' -C < scripts/init_database.sql

# Create the bronze tables (must run in the DataWarehouse DB context)
sudo docker exec -i mssql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa \
  -P 'DevPassw0rd!' -C -d DataWarehouse < scripts/create_table
```

`scripts/init_database.sql` **drops and recreates** the `DataWarehouse` database
every run — do not run it against a database you want to keep.
