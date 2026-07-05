# Database Design

# EngineerOS Database

## Database

PostgreSQL

---

# Tables

## Users

| Field | Type |
|---------|------|
| id | UUID |
| name | VARCHAR |
| email | VARCHAR |
| password_hash | VARCHAR |
| created_at | TIMESTAMP |

---

## Projects

| Field | Type |
|---------|------|
| id | UUID |
| user_id | UUID |
| title | VARCHAR |
| description | TEXT |
| status | VARCHAR |
| created_at | TIMESTAMP |

---

## Agents

| Field | Type |
|---------|------|
| id | UUID |
| project_id | UUID |
| agent_name | VARCHAR |
| status | VARCHAR |
| started_at | TIMESTAMP |
| completed_at | TIMESTAMP |

---

## Conversations

| Field | Type |
|---------|------|
| id | UUID |
| project_id | UUID |
| created_at | TIMESTAMP |

---

## Messages

| Field | Type |
|---------|------|
| id | UUID |
| conversation_id | UUID |
| sender | VARCHAR |
| message | TEXT |
| timestamp | TIMESTAMP |

---

## Sprint Tasks

| Field | Type |
|---------|------|
| id | UUID |
| project_id | UUID |
| title | VARCHAR |
| description | TEXT |
| status | VARCHAR |
| priority | VARCHAR |

---

## Generated Files

| Field | Type |
|---------|------|
| id | UUID |
| project_id | UUID |
| file_name | VARCHAR |
| file_type | VARCHAR |
| content | TEXT |