# ER Diagram

```mermaid
erDiagram

USERS ||--o{ PROJECTS : owns

PROJECTS ||--o{ CONVERSATIONS : contains

CONVERSATIONS ||--o{ MESSAGES : includes

PROJECTS ||--o{ AGENTS : uses

PROJECTS ||--o{ SPRINT_TASKS : contains

PROJECTS ||--o{ GENERATED_FILES : generates
```