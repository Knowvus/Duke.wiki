# MILESTONES

[ ] Add welcome message to service upon connecting
[ ] display curl command options
[ ] Pre-Create short-script shell commands
[ ] Add Swagger.ui for auto-endpoint detection (OpenAPI)

[CONFIGURATION](#configuration) | [LOCAL TESTING](#local-testing) | [REVIEW SECRETS](#review-secrets)

# CONFIGURATION
## Infrastructure
- Github Actions
- Rust
- Digital Ocean
- Infisical
- Docker

## Platforms
- Deployment: Linux 86x64amd
- Local: Mac Sequoia

# LOCAL TESTING
Run the Server Locally:
```
cargo run
```
Send Endpoint POST
```
Access http://localhost:3030/reverse via Postman or curl to test.
```

# REVIEW SECRETS
```
infisical secrets --env=prod
```
Other Envs:
```
staging
dev
```