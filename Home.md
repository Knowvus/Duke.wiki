Welcome to the Duke_rs Wiki! 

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
---
<div class="markdown-heading" dir="auto" style="box-sizing: border-box; position: relative; color: rgb(218, 228, 237); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(8, 10, 13); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="heading-element" dir="auto" style="box-sizing: border-box; margin-top: var(--base-size-24); margin-bottom: var(--base-size-16); font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--darkreader-border--borderColor-muted, var(--darkreader-border--color-border-muted));">COMPONENTS</h2><a id="user-content-components" class="anchor" aria-label="Permalink: COMPONENTS" href="https://github.com/Knowvus#components" style="color: var(--darkreader-text--fgColor-accent, var(--darkreader-text--color-accent-fg)); box-sizing: border-box; background-color: transparent; text-decoration: underline; float: left; padding-right: var(--base-size-4); margin: auto; line-height: 1; position: absolute; top: 16.8229px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: var(--borderRadius-medium); opacity: 0; justify-content: center; align-items: center; transform: translateY(calc(-50% - 0.3rem)); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div><markdown-accessiblity-table data-catalyst="" style="box-sizing: border-box; display: block; color: rgb(218, 228, 237); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(8, 10, 13); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Category | Component | Description | Server Details | Cost
-- | -- | -- | -- | --
Infrastructure | Duke | Server | Container - Droplet: 1vCPU / 512MB / 10 GB Disk / 0.5 TB / Ubuntu 24.04 (LTS) x64 | $4/mo + $0.018/hr
Features | Tassadar | Knowledge Framework | N/A | N/A
Features | Fenix | Frame Processing, Semantic Process & Vector Embedding | N/A | N/A
Features | Overmind | Modal Recorder | N/A | N/A
Storage | Kerrigan | Postgres | Container - Droplet: 1vCPU / 2GB / 50 GB Disk / 2 TB / Ubuntu 24.04 (LTS) x64 | $12/mo + $0.018/hr
Observability | Artanis | Observability | N/A | N/A
Platform Tools | Duran | CICD Automation | N/A | N/A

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

## MONTHLY COST TO OPERATE
**FIXED**
```
Duke-COST:               $   4.00
Kerrigan-COST:           $  12.00
Duke-TRANSFER-LIMIT:          0.5 TB
Kerrigan-TRANSFER-LIMIT:      2.0 TB
```
**VARIABLE**
```
Duke-RATE-HR:            $  0.018
Kerrigan-RATE-HR:        $  0.018
Duke-VOLUME:                  1.0 TB <VALIDATE>
Kerrigan-VOLUME:              1.0 TB <VALIDATE>
Duke-COST:               $ 500.00    <VALIDATE>
Kerrigan-COST:           $ 100.00    <VALIDATE> 
```
**TOTAL**
```
Fixed:                   $  20
Variable:                $ 600
Total:                   $ 620
```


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
        
3) Artanis    [Observability]
4)   
5) Kerrigan   [Postgres]



## OVERVIEW

[Resources](#RESOURCES)

[Components](#COMPONENTS) 

[Architectural Decision Review](#ADR) 

👩‍💻 **RESOURCES**

- [Lucid](https://lucid.app/lucidchart/27a4f1ab-1925-4b57-b286-d59169d5385b/edit?invitationId=inv_c172e4c8-e0a9-4258-a836-6ee22863362c&page=qAbGdBw9_a6I#) - Master Architecture Diagram

  (+) [Eraser](https://app.eraser.io/workspace/QFzM4xawEp5SQTKiSW56) - Diagram Accelerator (Reduce Cycle Time via AI for Pareto Start)
- [Digital Ocean](https://DigitalOcean.com)       -  Infrastructure-as-a-Service           (Compute, Storage [RAM, SSD, CPU, GPU, NPU])
- [Cloud Flare](https://Cloudflare.com)           -  Hosting
- [Github](https://Github.com/Knowvus.com)        -  Codebase + CI/CD
- [Docker](https://Docker.com)                    -  Containerization  Deployment
