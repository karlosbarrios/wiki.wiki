docker compose down \n
docker rm -f reverse-proxy || true
docker rmi -f reverse-proxy-reverse-proxy || true
docker rmi -f nginx:latest nginx:stable || true
docker system prune -af
docker compose build --no-cache
docker compose up -d
