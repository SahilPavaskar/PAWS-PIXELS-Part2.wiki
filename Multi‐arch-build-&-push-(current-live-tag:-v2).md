docker login
docker buildx create --use 2>/dev/null || true
docker buildx build \
  -f DockerContainer/Dockerfile \
  -t sahil0708/static-site:v2 \
  --platform linux/amd64,linux/arm64 \
  --push .
