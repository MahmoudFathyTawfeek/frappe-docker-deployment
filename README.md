# Frappe Docker Deployment — HR Photo Check-in

Docker deployment for a custom Frappe/ERPNext/HRMS setup with a
selfie-based check-in feature, added via the `hr_photo_checkin` app
and a build-time Vite alias override.

## Stack

- Frappe v16 / ERPNext v16 / HRMS v16
- [hr_photo_checkin](https://github.com/MahmoudFathyTawfeek/hr_photo_checkin) (branch: `vite-alias`)

## How it works

- `apps.json` tells `bench init` which apps/branches to install (the
  official frappe_docker pattern — this avoids version mismatches
  between frappe/erpnext/hrms).
- `patches/hrms-vite-alias.patch` patches HRMS's `vite.config.js` to
  swap in our own `CheckInPanel.vue` at build time (only when
  `HR_OVERRIDE_DIR` is set — otherwise HRMS builds 100% stock).
- The real validation lives server-side on `Employee Checkin` — the
  UI override is just convenience, not the security guarantee.

## Quick start

```bash
git clone <this-repo-url>
cd frappe-docker-deployment
docker compose build --no-cache
docker compose up -d
docker logs -f hr-checkin-app
```

Wait for `web.1 | * Running on http://0.0.0.0:8000`, then open: http://localhost:8000/hrms/login

(The selfie check-in panel is in the **mobile/PWA portal** at `/hrms`,
not the desk view at `/app`.)

## Default credentials

- Site: `frontend`
- Admin: `Administrator` / `admin`

The Administrator has no linked Employee, so it can't use the check-in
portal. Create an Employee + linked User from `/app`, then set a
password:

```bash
docker exec -it hr-checkin-app bash
bench --site frontend set-password <employee-email>
```

## Testing on a real phone

Camera access needs HTTPS. Use `ngrok http 8000`, then inside the
container:

```bash
bench --site frontend set-config host_name "https://<ngrok-domain>"
bench --site frontend set-config allow_cors "https://<ngrok-domain>"
```

## Common issues

- **CSRF error on photo upload** → log out/in to refresh the session.
- **Redis connection errors** → check `common_site_config.json` points
  to the `redis` container, not `127.0.0.1`.

## Project structure

.

├── Dockerfile

├── docker-compose.yml

├── apps.json

├── patches/hrms-vite-alias.patch

└── scripts/entrypoint.sh