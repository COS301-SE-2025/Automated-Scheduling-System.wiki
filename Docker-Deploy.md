## Deployment
Make sure docker is installed and setup - check out this article to install Docker on linux: [Docker Install](https://github.com/COS301-SE-2025/Automated-Scheduling-System/wiki/Docker-Install)

## Method 1(Recommended for single server) - Local Deployment:

### Git clone repo
* `git clone https://github.com/COS301-SE-2025/Automated-Scheduling-System.git`
* `cd Automated-Scheduling-System && cp .env.example .env` - Make sure to edit .env file if default ports are in use

### Build and run containers
* `docker-compose up --build -d`

## Method 2(More scalable and intended for when there are multiple servers - it is deprecated for now) - Cloud Platform Deployment:

### Pull docker images
* `docker pull johnakrause/scheduling-frontend:latest`
* `docker pull johnakrause/scheduling-backend:latest`

### Create docker-compose file
# Create app directory
```
mkdir -p ~/scheduling-app && cd ~/scheduling-app
```

# Create docker-compose.prod.yml
```
cat > docker-compose.prod.yml << 'EOF'
services:
  app:
    image: johnakrause/scheduling-backend:latest  # Pulls from Docker Hub
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      APP_ENV: production
      PORT: 8080
      BLUEPRINT_DB_HOST: psql_bp
      BLUEPRINT_DB_PORT: 5432
      BLUEPRINT_DB_DATABASE: ${BLUEPRINT_DB_DATABASE}
      BLUEPRINT_DB_USERNAME: ${BLUEPRINT_DB_USERNAME}
      BLUEPRINT_DB_PASSWORD: ${BLUEPRINT_DB_PASSWORD}
      BLUEPRINT_DB_SCHEMA: ${BLUEPRINT_DB_SCHEMA}
    depends_on:
      psql_bp:
        condition: service_healthy
    networks:
      - blueprint

  frontend:
    image: johnakrause/scheduling-frontend:latest  # Pulls from Docker Hub
    restart: unless-stopped
    depends_on:
      - app
    ports:
      - "80:5173"
    networks:
      - blueprint

  psql_bp:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${BLUEPRINT_DB_DATABASE}
      POSTGRES_USER: ${BLUEPRINT_DB_USERNAME}
      POSTGRES_PASSWORD: ${BLUEPRINT_DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${BLUEPRINT_DB_USERNAME} -d ${BLUEPRINT_DB_DATABASE}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - blueprint

volumes:
  postgres_data:

networks:
  blueprint:
EOF
```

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



***


## Development

### How do build docker images
* `docker build -f frontend/Dockerfile.frontend -t johnakrause/scheduling-frontend:latest ./frontend`
* `docker build -f internal/Dockerfile.internal -t johnakrause/scheduling-backend:latest .`

## Push docker images
Make sure you are logged in first with `docker login`
* `docker push <docker-username>/scheduling-frontend:latest`
* `docker push <docker-username>/scheduling-backend:latest`