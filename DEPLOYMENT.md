# Deploying OpenUI on Your Website

This guide explains how to deploy OpenUI and add your own logo to the frontend.

---

## Quick Start with Docker

### 1. Pull and Run the Image

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  -e WEBUI_NAME="My Company AI" \
  -e WEBUI_LOGO_URL="https://example.com/my-logo.png" \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

The app will be available at `http://localhost:3000`.

---

## Adding Your Logo

Set the `WEBUI_LOGO_URL` environment variable to the URL of your logo image. The logo will appear at the top of the sidebar alongside the default OpenUI logo.

**Supported formats:** PNG, SVG, JPEG, WebP

**Example:**

```bash
WEBUI_LOGO_URL="https://cdn.example.com/company-logo.png"
```

Your logo is displayed at `44×44 px` in the sidebar. Use a square or nearly square image for the best result.

---

## Customizing the App Name

```bash
WEBUI_NAME="My Company AI"
```

---

## Docker Compose Deployment

Create a `docker-compose.yml`:

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: always
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    environment:
      # Point to your Ollama instance (if using one)
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
      # App name shown in the browser tab and sidebar
      - WEBUI_NAME=My Company AI
      # URL of your logo image — appears in the sidebar next to the default logo
      - WEBUI_LOGO_URL=https://cdn.example.com/company-logo.png
      # Secret key for sessions — change this before going to production!
      - WEBUI_SECRET_KEY=change-me-in-production

volumes:
  open-webui:
```

Start it:

```bash
docker compose up -d
```

---

## Deploying Behind a Reverse Proxy (nginx)

Example nginx configuration for `ai.example.com`:

```nginx
server {
    listen 80;
    server_name ai.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name ai.example.com;

    ssl_certificate     /etc/letsencrypt/live/ai.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ai.example.com/privkey.pem;

    client_max_body_size 100M;

    location / {
        proxy_pass         http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

Obtain a free TLS certificate with Certbot:

```bash
certbot --nginx -d ai.example.com
```

---

## Environment Variable Reference

| Variable | Default | Description |
|---|---|---|
| `WEBUI_NAME` | `Open WebUI` | Application name shown in the browser and header |
| `WEBUI_LOGO_URL` | *(empty)* | URL of your logo image, displayed in the sidebar |
| `WEBUI_SECRET_KEY` | *(empty)* | Secret key for signing sessions — **always set this in production** |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | URL of your Ollama backend |
| `OPENAI_API_KEY` | *(empty)* | OpenAI (or compatible) API key |
| `OPENAI_API_BASE_URL` | *(empty)* | Custom OpenAI-compatible API base URL |
| `WEBUI_AUTH` | `True` | Set to `False` to disable authentication (single-user mode) |
| `DEFAULT_LOCALE` | `en` | Default UI language |
| `CORS_ALLOW_ORIGIN` | `*` | Allowed CORS origins — restrict this in production |

For a full list of configuration options see the [Open WebUI documentation](https://docs.openwebui.com).

---

## Building from Source

```bash
# Clone the repository
git clone https://github.com/TensrAI/OpenUI.git
cd OpenUI

# Build the Docker image
docker build -t my-open-webui .

# Run your custom build
docker run -d \
  -p 3000:8080 \
  -v open-webui:/app/backend/data \
  -e WEBUI_NAME="My Company AI" \
  -e WEBUI_LOGO_URL="https://cdn.example.com/logo.png" \
  --name my-open-webui \
  --restart always \
  my-open-webui
```
