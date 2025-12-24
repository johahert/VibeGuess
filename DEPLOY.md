# Deployment Guide for Raspberry Pi

This guide explains how to deploy VibeGuess to a Raspberry Pi using Docker, Nginx, and Cloudflare Tunnel.

## Prerequisites

1.  **Raspberry Pi** running a 64-bit OS (e.g., Raspberry Pi OS 64-bit or Debian/Ubuntu).
    *   *Note: Azure SQL Edge requires a 64-bit OS.*
2.  **Docker** and **Docker Compose** installed on the Pi.
    ```bash
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
    sudo usermod -aG docker $USER
    # Log out and back in
    ```

## Deployment Steps

### 1. Transfer Files
Copy the project files to your Raspberry Pi. You can use `git clone` or `scp`.
You need the entire repository, or at least:
- `src/` folder
- `docker-compose.yml`
- `nginx.conf`
- `.env.example`

### 2. Configure Environment
Create a `.env` file from the example:
```bash
cp .env.example .env
```
Edit `.env` and fill in your secrets:
- `DB_PASSWORD`: Set a strong password.
- `JWT_SECRET`: Generate a long random string.
- `OPENAI_API_KEY`: Your OpenAI key.
- `SPOTIFY_CLIENT_ID` & `SECRET`: Your Spotify App credentials.
- `CLOUDFLARE_TUNNEL_TOKEN`: See step 3.

### 3. Setup Cloudflare Tunnel
1.  Go to the [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/).
2.  Navigate to **Networks > Tunnels**.
3.  Create a new tunnel.
4.  Choose **Docker** as the environment.
5.  Copy the **Tunnel Token** (it's the long string after `--token` in the installation command).
6.  Paste this token into your `.env` file as `CLOUDFLARE_TUNNEL_TOKEN`.
7.  **Configure the Public Hostname** in Cloudflare Dashboard:
    -   **Domain**: your-domain.com
    -   **Service**: `http://nginx:80` (Note: use the service name `nginx`, not localhost).

### 4. Run the Application
Start the services:
```bash
docker compose up -d --build
```

### 5. Verify
-   Check status: `docker compose ps`
-   View logs: `docker compose logs -f`
-   Access your site at the domain you configured in Cloudflare.

## Troubleshooting
-   **Database Connection**: If the API fails to connect to the DB initially, it might be because the DB is still starting up. The `restart: always` policy should handle this, but you can manually restart the api: `docker compose restart api`.
-   **Architecture**: Ensure you are on a 64-bit OS. Run `uname -m` to check (should be `aarch64`).
