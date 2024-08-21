# Current Milestones

- [ ] Setup User Table
- [ ] Setup Task Table
- [ ] Confirm Inbound Server Requests can be Recieved & Processed
   - [ ] Create User
      - [ ] Prevent Duplicates
      - [ ] Require Valid Email Address Format
   - [ ] Create Task
      - [ ] Require Any string

## DEPLOYMENT STATUS
[![Build and Deploy](https://github.com/Knowvus/Kerrigan/actions/workflows/build_and_deploy.yaml/badge.svg)](https://github.com/Knowvus/Kerrigan/actions/workflows/build_and_deploy.yaml)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## SUMMARY
## Overview## Overview
- [Analytics](#ANALYTICS)
- [ ] Capacity
- [ ] Costs
- [Storage](#STORAGE)
- [ ] Postgres
- [Credentials](#CREDENTIALS)
- [Migrations](#MIGRATIONS)
- [ ] Alembic
- [Containerization](#CONTAINERIZATION)
- [ ] Docker
- [Deployment](#DEPLOYMENT)
- [Project Setup](#PROJECT-SETUP)
- [Branches](#BRANCHES)
- [ ] main
- [CI/CD](#CI/CD)
- [ ] build_and_push.yaml
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## STORAGE
```
Postgres 16
```
## CREDENTIALS
```
DOCKER_USERNAME
DOCKER_PASSWORD
KNOWN_HOSTS
DROPLET_SSH_BASE64
DROPLET_IP

ID DB, User, Password
ENV POSTGRES_DB=mydatabase
ENV POSTGRES_USER=myuser
ENV POSTGRES_PASSWORD=mypassword
EXPOSE 5432

```
## MIGRATIONS
```
Alembic
```
## CONTAINERIZATION
```
Docker Name: kerrigan
```
## DEPLOYMENT
```
PORT: 8000
PACKAGING: Poetry
```
## PROJECT SETUP
```
1) Create Github Repo
2) Create Digital Ocean Droplet
3) Store SSH on DO Droplet & Github Repo Secrets
```
## Branches
```
- main
```
## CI/CD Jobs
```
- Checkout repository
- Login to Docker Hub
- Build Docker Image
- Push Docker Image to Docker Hub
- Install SSH Client
- Add SSH Key
- Deploy Docker Container on Droplet
```

# Config Steps

**Activate Poetry Enviornment**
source $(poetry env info --path)/bin/activate

# User Permissions in Kerrigan
GRANT ALL PRIVILEGES ON DATABASE mydatabase TO myuser;


**Step 1: Install Poetry**
curl -sSL https://install.python-poetry.org | python3 -

**Step 2: Create a New Project with Poetry**
poetry new kerrigan
cd kerrigan

{If Project Already Exists}
Mac:                brew install poetry
Windows:            poetry init

**Step 3: Initialize a Poetry Environment**
poetry install

**Step 4: Create and Activate Virtual Environment**
poetry shell

**Step 5: Add Alembic to the Project**
poetry add alembic

**Step 6: Initialize Alembic**
alembic init alembic

**Step 7: Configure Alembic**
nano alembic.ini
# Update sqlalchemy.url with your database URL [one-time]

**Step 8: Create Alembic Migration Script**
alembic revision --autogenerate -m "Create USER_USERS table"

# Add the table creation code in upgrade() and dropping code in downgrade()
**Step 9: Apply the Migration**
alembic upgrade head


# ROADMAP

# REGISTRATION PROCESS
- 1) USER ENTERS EMAIL ADDRESS AND CLICKS REGISTER
- 2) CHECK FOR DUPLICATE EMAIL
- 3) IF EMAIL IS NOT DUPLICATE, CREATE NEW USER
- 4) SEND EMAIL TO USER WITH CONFIRMATION LINK
- 5) USER CLICKS CONFIRMATION LINK
- 6) USER IS NOW REGISTERED

# COMPLETED
1) Created User Table
2) Complete Migration
3) Add DBController in Duke
4) Add Endpoint to Add User
5) Add User
6) Add Unit, Integration, and E2E testing across a synchronized deployment

# Product Callouts
1) Some Users don't submit enough context
2) Some Users don't submit the relevant context
3) Omnai taps all datasources and provides the OmniscAIent response



# STUFF
1`) Require Label
2) Auto apply all issues to Knowvus Project
3) Autoset New Status