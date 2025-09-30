# Resume Request Email Server

Automates sending your resume whenever someone fills out the request form on your site. The stack combines a static landing page, an n8n workflow that listens for incoming requests, and Docker Compose to bundle everything.

## How It Works
- Front end: `site/index.html` hosts a simple form where visitors share their name and email.
- Webhook: the form posts to the public n8n webhook (`/webhook/resume`).
- Workflow: n8n validates the submission, attaches `resume/resume.pdf`, and sends the email using the SMTP credentials you configure inside n8n.
- Routing: an Nginx reverse proxy serves the form and forwards webhook traffic to n8n.

## Repository Layout
- `docker-compose.yaml` launches the n8n container and mounts the persistent volumes it needs.
- `site/` contains the static landing page that collects resume requests.
- `resume/` is a bind-mounted directory that must contain the PDF you want to send.
- `nginx/default.conf` is the server block you deploy on your Nginx host for both the landing page and the n8n subdomain.
- `n8n_data/` stores the n8n database, execution logs, and credentials (ignored by Git).
- `.env` holds container configuration, UI login, and base URL settings for n8n.

## Prerequisites
- Docker Engine 20.10+ and the Docker Compose plugin.
- An SMTP account (SendGrid, SES, custom mail server, etc.) that n8n can use for outbound email.
- Nginx 1.20+ on the host that will publish the site and proxy n8n.
- DNS records for the domains you plan to serve (`resume.example.com`, `n8n.example.com`).

## Creating the .env File
1. Create a file named `.env` in the repository root (next to `docker-compose.yaml`).
2. Populate it with your secrets and hostnames. The minimum required keys look like this:
   ```
   N8N_USER=admin@example.com
   N8N_PASS=replace-with-a-strong-password
   N8N_ENCRYPTION_KEY=$(openssl rand -base64 32)
   N8N_PROTOCOL=http
   N8N_HOST=resume.example.com
   N8N_PORT=5678
   N8N_SECURE_COOKIE=false
   N8N_TRUSTED_PROXIES=*
   WEBHOOK_URL=https://resume.example.com
   N8N_PATH=/
   ```
3. Replace the placeholder values with your own. Generate a fresh `N8N_ENCRYPTION_KEY` using the `openssl` command shown above or any other secure random generator.
4. Store the `.env` file in your password manager only; `README.md` and `.gitignore` already ensure it stays out of Git.

## Initial Setup
1. Review the `.env` section above and confirm the file contains the right credentials and URLs for your deployment.
2. Place your current resume at `resume/resume.pdf`. The repository ignores this file so you can update it without touching Git history.
3. Start n8n:
   ```bash
   docker compose up -d n8n
   ```
4. Log in to n8n at `http://<host>:5678` (or through your reverse proxy at `https://n8n.<domain>`), sign in with the credentials from `.env`, and open the existing workflow.
5. Configure email credentials inside n8n (Settings -> Credentials -> New Credential -> Email). Update the "Send Email" node to use that credential and set a verified From address.
6. Test the flow by submitting the form or sending a POST request:
   ```bash
   curl -X POST \
        -H "Content-Type: application/json" \
        -d '{"name": "Test User", "email": "test@example.com"}' \
        https://resume.<domain>/webhook/resume
   ```
   Check the recipient inbox and the n8n execution log (Executions tab) to confirm the flow runs end to end.

## Configure Nginx
- Copy `nginx/default.conf` to your server (for example `/etc/nginx/conf.d/resume.conf`).
- Replace `resume.jaredwerts.com` and `n8n.jaredwerts.com` with your real domains if they differ.
- Ensure the `root` directive points to the directory where you deploy the contents of `site/`.
- Reload Nginx after validating the config:
  ```bash
  sudo nginx -t
  sudo systemctl reload nginx
  ```
- If you terminate TLS at Nginx, update `WEBHOOK_URL`, `N8N_PROTOCOL`, and the form action URL in `site/index.html` to use `https`.

## Deployment Notes
- Keep `resume/resume.pdf` up to date and restart the n8n container (`docker compose restart n8n`) after replacing the file so the mount refreshes.
- Schedule TLS certificate renewal on the Nginx host (Certbot or your preferred ACME client).
- Back up `n8n_data/` regularly; it contains the SQLite database, credentials, and execution history.

## Maintenance
- `docker compose logs -f n8n` follows workflow execution logs.
- `sudo journalctl -u nginx -f` tails Nginx logs on most systemd hosts.
- `docker compose pull && docker compose up -d` updates container images when new versions ship.
- Export the n8n workflow periodically (Projects -> Export) so you can recover quickly if the SQLite database becomes corrupted.

With the stack running behind Nginx, every new request through the form triggers n8n to email back your latest resume automatically.
