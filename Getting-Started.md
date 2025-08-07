## Getting Started

### In root
```bash
cp .env.example .env
```
Update .env with postgres details

### In frontend
```bash
cp .env.example .env
```
## Prerequisites:
- PostgreSQL is running and the target database exists - you can run postgres database with: `docker-compose up -d scheduling_db`
- Your `.env` file is correctly configured to match your local database
- Node version 22.18.0
- Go is installed and in PATH

## Running the code:
1. Install dependencies:
```bash
   go mod tidy
   ```
2. Run migrations:
```bash
   make migrate
   ```
4. Start the server 
```bash
    npm install yarn --global
    make run
   ```

### Run build make command with tests
```bash
    make all
```

### Build the application
```bash
    make build
```

### Create DB container
```bash
    make docker-run
```

### Shutdown DB Container
```bash
    make docker-down
```

### DB Integrations Test:
```bash
    make itest
```

### Live reload the application:
```bash
    make watch
```

### Run the test suite:
```bash
    make test
```

### Clean up binary from the last build:
```bash
    make clean
```
