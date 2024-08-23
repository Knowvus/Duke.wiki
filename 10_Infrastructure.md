[MILESTONES](#milestones) | [CONFIGURATION](#configuration) | [LOCAL TESTING](#local-testing) | [REVIEW SECRETS](#review-secrets)

# MILESTONES
```
[ ] Add Message to Service Upon Connecting
    - Welcome to Duke - Server.  Available Endpoints are as follows:
[ ] Display Curl Commands:
    - curl -X POST http://68.183.104.79:8080/create_user -d "mkaminski1337@Gmail.com"
    - curl -X POST http://68.183.104.79:8080/create_task -d "Hello, World!"
[ ] Duran: Shell Commands:
    - curl -X POST http://IP_ADDRESS:PORT/ENDPOINT MOD INPUT
[ ] Add Swagger.ui for auto-endpoint detection (OpenAPI)
```

# CONFIGURATION
## Infrastructure
- Github Actions
- Rust
- Digital Ocean
- Infisical
- Docker
- Depot <PENDING - Enhances
## Platforms
- Deployment: Linux 86x64amd
- Local: Mac Sequoia

# LOCAL TESTING
Run the Server Locally:
```
cargo clean
cargo build
cargo run
```
Send Endpoint POST
```
Access http://localhost:3030/reverse via Postman or curl to test.
```

# Docker

```
docker ps | Lists active containers
docker ps -a | Lists all containers
docker stop [container name] | Stops container
docker rm [container name] | Removes container (Must be stopped first)
docker logs [container name] | Review docker logs
```
