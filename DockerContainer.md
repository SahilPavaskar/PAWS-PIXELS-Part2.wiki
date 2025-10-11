# DockerContainer

## Overview
- Base image: `nginx:alpine`
- Serves static files from `/usr/share/nginx/html`
- Runs with `--restart unless-stopped`
- SPA routing supported via `nginx.conf` (fallback to `index.html`)

## Files (in repo)
```
part2/
└─ DockerContainer/
   ├─ Dockerfile
   └─ nginx.conf           # for SPA routes (/signin, etc.)
```

## Dockerfile
```dockerfile
FROM nginx:alpine
COPY site/ /usr/share/nginx/html
COPY DockerContainer/nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
```

## nginx.conf (SPA fallback)
```nginx
events {}
http {
  include       /etc/nginx/mime.types;
  default_type  application/octet-stream;

  server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    # SPA routing: serve index.html for unknown client-side routes
    location / {
      try_files $uri $uri/ /index.html;
    }
  }
}

```

## Build & run locally
```bash
# from repo root (part2/)
docker build -f DockerContainer/Dockerfile -t static-site:local .
docker run -d --name static-site -p 8080:80 static-site:local
# open http://localhost:8080
```

## Multi-arch build & push (live tag: v2)
```bash
docker login
docker buildx create --use 2>/dev/null || true
docker buildx build \
  -f DockerContainer/Dockerfile \
  -t sahil0708/static-site:v2 \
  --platform linux/amd64,linux/arm64 \
  --push .
```

## Update image later
```bash
docker buildx build -f DockerContainer/Dockerfile \
  -t sahil0708/static-site:v3 \
  --platform linux/amd64,linux/arm64 \
  --push .
```

## Verify container (EC2 or local)
```bash
docker ps
curl -I http://localhost   # expect HTTP/1.1 200 OK
```
- [X] Docker Hub tag page (e.g., `sahil0708/static-site:demo-v6`)
<img width="1707" height="960" alt="image" src="https://github.com/user-attachments/assets/6b242847-235d-4ca7-aa87-c1dd002f3a8b" />



## Troubleshooting
- **/signin (or other deep routes) 404:** ensure `nginx.conf` is copied and includes `try_files $uri $uri/ /index.html;`
- **“no matching manifest for linux/amd64”:** rebuild & push multi-arch with `--platform linux/amd64,linux/arm64`
- **Port already in use:** run with `-p 8081:80` and visit `http://localhost:8081`
