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
