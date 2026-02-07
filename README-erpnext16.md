# ERPNext v16 – One-command Docker setup

This setup runs **ERPNext v16** (image `frappe/erpnext:v16.3.0`) with a single site so you can open **http://localhost:8080** and log in immediately after the first run.

## Requirements

- Docker Engine and Docker Compose v2
- Enough disk space (~2 GB for images and data)
- First run can take **5–10 minutes** (site creation and app install)

## Quick start

```bash
# From the folder containing docker-compose-erpnext16.yml
docker compose -f docker-compose-erpnext16.yml up -d
```

Then:

1. Wait until the `create-site` container has finished (first run: several minutes). Check with:
   ```bash
   docker compose -f docker-compose-erpnext16.yml logs create-site
   ```
   When you see the site created (or “Site localhost already exists”), the stack is ready.

2. Open **http://localhost:8080** in your browser.

3. Log in:
   - **Username:** `Administrator`
   - **Password:** `admin`

Change the admin password after first login.

## What this compose does

- Uses **ERPNext v16.3.0** (Frappe/ERPNext v16).
- Creates a single site named **localhost** so `http://localhost:8080` works without editing `/etc/hosts`.
- Installs the **ERPNext** app on that site.
- Uses **MariaDB 10.6**, **Redis 6.2**, and the standard Frappe/ERPNext services (backend, frontend, queue, scheduler, websocket).
- If the site **localhost** already exists (e.g. after a previous run), it skips site creation and only ensures the default site is set.

## Useful commands

```bash
# Start (detached)
docker compose -f docker-compose-erpnext16.yml up -d

# View logs (all services)
docker compose -f docker-compose-erpnext16.yml logs -f

# View logs (create-site only)
docker compose -f docker-compose-erpnext16.yml logs create-site

# Stop
docker compose -f docker-compose-erpnext16.yml down

# Stop and remove volumes (full reset)
docker compose -f docker-compose-erpnext16.yml down -v
```

## Notes

- **Port:** The app is exposed on host port **8080**. Change the `ports` section under `frontend` if you need another port.
- **Passwords:** Default DB root and admin password are `admin`. Change them for any non-local use.
- **Project name:** If you don’t pass `-p`, Compose uses the directory name. To fix the project name (and thus volume names), use for example:
  ```bash
  docker compose -p myerp16 -f docker-compose-erpnext16.yml up -d
  ```
