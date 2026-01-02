# Data Model: Todo Console App

**Feature**: Todo Console App
**Date**: 2026-01-02
**Entities**: Task

## Overview

Data model for the Phase I In-Memory Todo Python Console App. Defines the structure and relationships of the core entities.

## Entity: Task

### Attributes

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | int | Yes | Auto-generated unique identifier for the task |
| title | str | Yes | Title/description of the task (min 1 char) |
| description | str | No | Detailed description of the task |
| status | str | Yes | Status of the task: "pending" or "completed" |

### Validation Rules

- `id`: Auto-incremented integer, unique across all tasks
- `title`: Required, minimum 1 character, maximum 200 characters
- `description`: Optional, maximum 1000 characters
- `status`: Must be either "pending" or "completed", defaults to "pending"

### State Transitions

- `pending` → `completed`: When task is marked as complete
- `completed` → `pending`: When task is marked as incomplete

### Relationships

- None (standalone entity)

## Entity: TodoService (Collection)

### Attributes

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| tasks | List[Task] | Yes | In-memory collection of all tasks |

### Validation Rules

- Tasks collection must maintain unique IDs
- Operations must validate task existence before modification
- All operations must preserve data integrity

## Sample Data Structure

```python
class Task:
    id: int
    title: str
    description: str
    status: str  # "pending" or "completed"

class TodoService:
    tasks: List[Task]
    next_id: int  # For auto-generating IDs
```

## Constraints

- All data stored in memory only (no persistence)
- Task IDs are immutable once created
- Task titles cannot be empty
- Task status can only be "pending" or "completed"