# Infrastructure and Deployment

## Hosting Environment

The automation platform is deployed on a self-hosted Debian Linux server.

The infrastructure consists of containerized workflow orchestration, persistent backend services, database storage, and an externally accessible webhook integration.

## Infrastructure Components

| Component | Deployment Method |
|---|---|
| Operating System | Debian Linux |
| Workflow Engine | Docker container |
| Backend API | Python virtual environment and systemd |
| Webhook Application | Separate systemd service |
| Database | PostgreSQL |
| External Connectivity | Cloudflare Tunnel |

## Python Environment

Python virtual environments provide dependency isolation for backend applications.

Example environment configuration:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Persistent Backend Services

The backend application is managed through systemd rather than relying on an interactive terminal session.

Example sanitized service configuration:

```ini
[Unit]
Description=Marketplace Intelligence API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/marketplace/backend
EnvironmentFile=/opt/marketplace/backend/.env
ExecStart=/opt/marketplace/.venv/bin/python -m uvicorn api:app --host 127.0.0.1 --port 8000
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

This example illustrates persistent service management. Production network bindings and application paths are intentionally omitted.

### Service Activation

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now marketplace-api.service
sudo systemctl status marketplace-api.service
```

### Service Monitoring

```bash
sudo journalctl -u marketplace-api.service -n 50 --no-pager
```

## Containerized Workflow Orchestration

n8n runs inside a Docker container with persistent storage and an automatic restart policy.

Container monitoring:

```bash
docker ps -a
docker logs --tail 50 automation-engine
```

Restart policy inspection:

```bash
docker inspect automation-engine \
  --format '{{.HostConfig.RestartPolicy.Name}}'
```

The deployed workflow container uses an `unless-stopped` restart policy.

## Application Health Monitoring

Backend availability can be checked using an HTTP health endpoint.

```bash
curl http://localhost:8000/health
```

Example response:

```json
{
  "status": "ok"
}
```

## Resource Monitoring

The following read-only commands are used to monitor server resource consumption.

### Filesystem Usage

```bash
df -h /
```

### Directory Storage Analysis

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

### PostgreSQL Storage

```bash
sudo du -sh /var/lib/postgresql
```

### Docker Storage

```bash
docker system df
```

### System Journal Storage

```bash
sudo journalctl --disk-usage
```

## Service Recovery

Persistent service management and container restart policies are used to support recovery following server restarts.

The infrastructure is designed to resume scheduled automation without requiring manual application startup.

## Security Considerations

- Environment-based credential management.
- API-key authentication for internal backend requests.
- Separation of public webhook and internal processing services.
- Localhost binding for the public webhook origin.
- HTTPS connectivity through Cloudflare Tunnel.
- Restricted publication of production configuration.

## Documentation Notice

Commands and configuration examples have been sanitized for public documentation. They illustrate the deployment methodology rather than provide an exact reproduction of the production environment.