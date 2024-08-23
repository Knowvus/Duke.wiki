Table of Contents
[MILESTONES](#milestones)[DIRECTORY STRUCTURE](#directory-structure)

# MILESTONES
    [ ] Add Duke Endpoints
       - create-user
         Email: Varchar constraint email
         Error Check - Duplicate
       - create-task
         UserID [Sys]
         String - Varchar
    [ ] Unit Tests
    [ ] Add Logging file which can be ingested by Artanis
    [ ] Codify Infrastructure Launch
    [ ] Build Artanis

# DIRECTORY STRUCTURE
```
Duke_rs/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── .vscode/
│   └── settings.json
├── src/
│   ├── db/
│   │   ├── connection.rs     # Handles the database connection logic
│   │   └── mod.rs            # Entry point for the `db` module, re-exports `connection`
│   ├── handlers.rs           # Contains the logic for handling HTTP requests
│   ├── main.rs               # The main entry point for the Duke service
│   ├── routes.rs             # Defines the HTTP routes for the Duke service
├── Cargo.toml                # Specifies dependencies and metadata for the Duke service
├── .dockerignore             # Specifies files to ignore in Docker builds
├── .gitignore                # Specifies files to ignore in Git
└── README.md                 # Documentation for the Duke service
```