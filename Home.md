Welcome to the Duke_rs Wiki!

## OVERVIEW

[Components](#COMPONENTS) 

[Architectural Decision Review](#ADR) 

[Resources](#RESOURCES)

## COMPONENTS

| Category       | Component | Description | Server Details | Cost |
|----------------|-----------|-------------|----------------|------|
| Infrastructure | [Duke](https://github.com/Knowvus/Duke) | Server | Container - Droplet: 1vCPU / 512MB / 10 GB Disk / 0.5 TB / Ubuntu 24.04 (LTS) x64 | $4/mo + $0.018/hr |
| Features       | [Tassadar](https://github.com/Knowvus/Tassadar) | Knowledge Framework | N/A | N/A |
| Features       | [Fenix](https://github.com/Knowvus/Fenix) | Frame Processing, Semantic Process & Vector Embedding | N/A | N/A |
| Features       | [Overmind](https://github.com/Knowvus/Overmind) | Modal Recorder | N/A | N/A |
| Storage        | [Kerrigan](https://github.com/Knowvus/Kerrigan) | Postgres | Container - Droplet: 1vCPU / 2GB / 50 GB Disk / 2 TB / Ubuntu 24.04 (LTS) x64 | $12/mo + $0.018/hr |
| Observability  | [Artanis](https://github.com/Knowvus/Artanis) | Observability | N/A | N/A |
| Platform Tools | [Duran](https://github.com/Knowvus/Duran) | CICD Automation | N/A | N/A |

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

**MILESTONES**

Feature: Launch CLI Server-DB Interface
1) Duke       [Server]
- [ ] **Initialize Server**
- [ ] **Endpoints**
  - [ ] /create-user
    -  [ ] _Data Validation: Check for Duplicates_
  - [ ] /create-task
- [ ]  **Logging**
  - [ ] Initialization
  - [ ] Endpoints
    - [ ] Logging Payload
    - [ ]  User_IP
    - [ ]  User_Email
    - [ ]  Datetime_Stamp
    - [ ]  Service_Name       
2) Artanis    [Observability]
3) Kerrigan   [Postgres]