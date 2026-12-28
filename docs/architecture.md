flowchart LR
    User[User]
    Frontend[Frontend Client]
    API[REST API Backend]
    DB[(Database)]
    LLM[External LLM API]

    User --> Frontend
    Frontend -->|HTTPS| API
    API -->|SQL| DB
    API -->|HTTPS / JSON| LLM
    LLM -->|JSON Response| API
    API -->|HTTPS| Frontend
sequenceDiagram
    actor User
    participant Frontend
    participant API as REST API Backend
    participant LLM as External LLM API
    participant DB as Database

    User->>Frontend: Click Extract Action Items
    Frontend->>API: Send note for analysis
    API->>DB: Read saved note
    DB-->>API: Return note content
    API->>LLM: Send note for AI analysis
    LLM-->>API: Return extracted action items
    API->>DB: Save action items
    DB-->>API: Confirm saved data
    API-->>Frontend: Return analysis results
    Frontend-->>User: Display action items
classDiagram
    class User {
        +int userId
        +string name
        +string email
        +register()
        +login()
    }

    class Note {
        +int noteId
        +string title
        +string content
        +datetime createdAt
        +createNote()
        +updateNote()
        +deleteNote()
    }

    class AIAnalysis {
        +int analysisId
        +string result
        +datetime analyzedAt
        +extractActionItems()
    }

    class Tag {
        +int tagId
        +string tagName
        +addTag()
        +removeTag()
    }

    User "1" --> "*" Note : creates
    Note "1" --> "0..1" AIAnalysis : analyzed by
    Note "*" --> "*" Tag : categorized by
