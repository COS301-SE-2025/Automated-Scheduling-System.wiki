## Deployment
Make sure docker is installed and setup - check out this article to install Docker on linux: [Docker Install](https://github.com/COS301-SE-2025/Automated-Scheduling-System/wiki/Docker-Install)

### Pull docker images
* `docker pull johnakrause/scheduling-frontend:latest`
* `docker pull johnakrause/scheduling-backend:latest`

### Create production .env
```
cat > .env << EOF
APP_ENV=production
PORT=8080
BLUEPRINT_DB_DATABASE=scheduling_prod
BLUEPRINT_DB_USERNAME=postgres
BLUEPRINT_DB_PASSWORD=your_secure_password
BLUEPRINT_DB_SCHEMA=public
EOF
```

### Run project
* `docker-compose -f docker-compose.prod.yml up -d`

# 3. Run production stack
docker-compose -f docker-compose.prod.yml up -d



## Development

### How do build docker images
* `docker build -f frontend/Dockerfile.frontend -t johnakrause/scheduling-frontend:latest ./frontend`
* `docker build -f internal/Dockerfile.internal -t johnakrause/scheduling-backend:latest .`

## Push docker images
Make sure you are logged in first with `docker login`
* `docker push <docker-username>/scheduling-frontend:latest`
* `docker push <docker-username>/scheduling-backend:latest`