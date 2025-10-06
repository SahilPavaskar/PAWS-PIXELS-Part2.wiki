# DockerContainer

## Image
- Base: `nginx:alpine`
- Serves static files from `/usr/share/nginx/html`
- SPA routing via `nginx.conf` (fallback to `index.html`)
- Runs with: `--restart unless-stopped`

## Build & run locally
```bash
docker build -f DockerContainer/Dockerfile -t static-site:local .
docker run -d --name static-site -p 8080:80 static-site:local
