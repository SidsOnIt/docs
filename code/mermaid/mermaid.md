```mermaid
pie title What do you spend your time on?
    "Jerking it" : 70
    "Sleep" : 30
```
```mermaid
graph TD
    A[Start] --> B(API Request)
    B --> C{Authenticated?}
    C -->|Yes| D[Fetch Data]
    C -->|No| E[Return 401 Error]
    D --> F[Send Response]
    F --> G[End]
    E --> G
```

```mermaid
sequenceDiagram
    autonumber
    Client->>+Server: GET /api/data
    alt Valid Token
        Server->>+Database: Query User Table
        Database-->>-Server: User Data
        Server-->>Client: 200 OK + Data
    else Invalid Token
        Server-->>-Client: 401 Unauthorized
    end
```
```mermaid
erDiagram
    USERS {
        int id PK
        string username
        string email
    }
    POSTS {
        int id PK
        string title
        int user_id FK
    }
    USERS ||--o{ POSTS : "creates"
```
```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : connect()
    Connecting --> Connected : success
    Connecting --> Disconnected : failure
    Connected --> Disconnected : disconnect()
    Connected --> [*]
```
```mermaid
classDiagram
    class User {
        +int id
        +String username
        +save()
    }
    class Authenticate {
        <<interface>>
        +validate_token()
    }
    User ..|> Authenticate : implements
```
```mermaid
gantt
    title Proxmox Setup Schedule
    dateFormat  YYYY-MM-DD
    section Hardware
    Install NVMe          :a1, 2026-05-01, 2d
    section Software
    Install Proxmox       :after a1, 3d
    Configure VMs         :5d
```
```mermaid
gitGraph
    commit
    commit
    branch feature/axum-auth
    checkout feature/axum-auth
    commit id: "Add JWT"
    commit id: "Add Middleware"
    checkout main
    merge feature/axum-auth
    commit
```
```mermaid
mindmap
  root((Rust))
	  ((Backend))
		  (Axum)
		  (Argon2)
		  (JsonWebToken)
		  (Postgres)
	  ((Frontend))
		  (Dioxus)
			  (Html)
			  (Css)
			  (Svg)
		  (Sqlite)
	  ((Shared))
		  (Tokio)
		  (Serde)
		  (Reqwest)
		  (Chrono)
		  (ThisError)
		  (Anyhow)
	  ((Infrastructure))
		  (Proxmox)
			  (NixOS)
		  (NPM)
		  
```
```mermaid
timeline
    title Rust Ecosystem Evolution
    2015 : Rust 1.0 Released
    2018 : Rust 2018 Edition
    2021 : Rust 2021 Edition
         : Const Generics
    2026 : Dioxus full-stack maturity
```
```mermaid
quadrantChart
    title Feature Prioritization
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    "JWT Auth" : [0.2, 0.9]
    "Redis Caching" : [0.7, 0.8]
    "Custom UI Themes" : [0.8, 0.2]
    "Fix Typo" : [0.1, 0.1]
```
