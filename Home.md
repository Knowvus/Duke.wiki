Welcome to the Duke_rs Wiki!

## OVERVIEW
- [Milestones](#MILESTONES)
- [Components](#COMPONENTS) 
- [Architectural Decision Review](#ADR) 
- [Resources](#RESOURCES)

## MILESTONES

### Phase 1

   - [x] Duke - Server
       - [x] /create-user
       - [x] /create-task
   - [x] Kerrigan - PostgresDB
       - [x] Create Users Table
       - [x] Create Tasks Table
   - [ ] Integrate - CRUD
       - [ ] Create_User
       - [ ] Create_Task 
    [ ] Artanis - Observability
       - [ ] Service Start Up
       - [ ] Service Shut Down
       - [ ] Duke Logs
       - [ ] Kerrigan Logs

### Phase 2
    [ ] Raynor - Website
       - [ ] UI
           - [ ]
       - [ ] Duke - Endpoints
           - [ ] /create-user
       - [ ] Download Text File [Replace with Modal]
    [ ] Integrate Endpoints
    [ ] E2E Testing [Raynor, Duke, Kerrigan]

[ ] Overmind - Modal
        - Streaming [Kafka]
        - Measure Latency, Bandwidth, etc for each input medium
    [ ] Duran - Platform
       - OpenAPI - [Swagger]
       [ ] Leveraging Swagger should be as easy as a port connection occurring
       [ ] Class/Feature Diagrams - [TBD]

# Infra Update
[ ] Kubernetes or Dockerswarm

## COMPONENTS

| Category       | Status | Component | Description | Server Details | Cost |
|----------------|--------|-----------|-------------|----------------|------|
| Web-Postgres-Server | [![Build and Deploy Docker Image](https://github.com/Knowvus/Duke_rs/actions/workflows/deploy.yml/badge.svg)](https://github.com/Knowvus/Duke_rs/actions/workflows/deploy.yml) | [Duke](https://github.com/Knowvus/Duke) | Server | 1vCPU / 512MB / 10 GB Disk / 0.5 TB / Ubuntu 24.04 (LTS) x64 | $4/mo + $0.018/hr |
| Storage        | [![Build and Deploy Docker Image](https://github.com/Knowvus/Kerrigan_rs/actions/workflows/deploy.yml/badge.svg)](https://github.com/Knowvus/Kerrigan_rs/actions/workflows/deploy.yml) | [Kerrigan](https://github.com/Knowvus/Kerrigan) | Postgres | 1vCPU / 2GB / 50 GB Disk / 2 TB / Ubuntu 24.04 (LTS) x64 | $12/mo + $0.018/hr |
| Features       | [Tassadar](https://github.com/Knowvus/Tassadar) | Knowledge Framework | NPU | N/A |
| Frame Processing | [Fenix](https://github.com/Knowvus/Fenix) | Frame Processing, Semantic Process & Vector Embedding | GPU | N/A |
| Modal| [Overmind](https://github.com/Knowvus/Overmind) | Modal Recorder | N/A | N/A |
| Observability  | [Artanis](https://github.com/Knowvus/Artanis) | Observability | 1vCPU / 512MB / 10 GB Disk / 0.5 TB / Ubuntu 24.04 (LTS) x64 | $4/mo + $0.018/hr |
| Platform | [Duran](https://github.com/Knowvus/Duran) | CICD Automation | N/A | N/A |

## [ADR](https://github.com/Knowvus/.github-private/blob/main/documentation/ARD-%7BTemplate%7D.md)

We use Architectural Decision Reviews to document and communicate significant architectural decisions to ensure clarity, consistency, and informed decision-making across the organization.

- **Context**: Background information and the rationale behind the decision.
- **Decision**: A clear statement of the chosen architectural decision.
- **Consequences**: Positive and negative outcomes of the decision.
- **Implementation Details**: Specifics on how the decision will be implemented.
- **Recommended Libraries**: Tools and libraries to be used.
- **Metrics for Performance**: Key metrics to monitor for assessing performance.
- **Best Practices**: Guidelines and practices to ensure quality and consistency.
- **Key Stakeholders**: Individuals responsible for and affected by the decision.