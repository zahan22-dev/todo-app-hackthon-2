# CLI Contract: Todo Console App

**Feature**: Todo Console App
**Date**: 2026-01-02
**Contract Version**: 1.0.0

## Overview

Contract defining the command-line interface for the Todo Console App. This document specifies the available commands, their parameters, expected inputs, and outputs.

## Command Interface

### Add Task Command
- **Command**: `add`
- **Syntax**: `add "title" "description"`
- **Parameters**:
  - title (string, required): Task title (min 1 char, max 200 chars)
  - description (string, optional): Task description (max 1000 chars)
- **Input**: Command and quoted parameters
- **Output**: Success message with assigned ID or error message
- **Example**: `add "Buy groceries" "Milk, bread, eggs"`

### View Tasks Command
- **Command**: `view`
- **Syntax**: `view`
- **Parameters**: None
- **Input**: Command only
- **Output**: List of all tasks with ID, title, status, and description
- **Example**: `view`

### Update Task Command
- **Command**: `update`
- **Syntax**: `update <id> "new title" "new description"`
- **Parameters**:
  - id (integer, required): Task ID
  - new title (string, required): New task title
  - new description (string, optional): New task description
- **Input**: Command with ID and quoted parameters
- **Output**: Success message or error message
- **Example**: `update 1 "Updated title" "Updated description"`

### Delete Task Command
- **Command**: `delete`
- **Syntax**: `delete <id>`
- **Parameters**:
  - id (integer, required): Task ID
- **Input**: Command with ID
- **Output**: Success message or error message
- **Example**: `delete 1`

### Complete Task Command
- **Command**: `complete`
- **Syntax**: `complete <id>`
- **Parameters**:
  - id (integer, required): Task ID
- **Input**: Command with ID
- **Output**: Success message or error message
- **Example**: `complete 1`

### Incomplete Task Command
- **Command**: `incomplete`
- **Syntax**: `incomplete <id>`
- **Parameters**:
  - id (integer, required): Task ID
- **Input**: Command with ID
- **Output**: Success message or error message
- **Example**: `incomplete 1`

### Help Command
- **Command**: `help`
- **Syntax**: `help`
- **Parameters**: None
- **Input**: Command only
- **Output**: List of available commands with usage
- **Example**: `help`

### Exit Command
- **Command**: `quit` or `exit`
- **Syntax**: `quit` or `exit`
- **Parameters**: None
- **Input**: Command only
- **Output**: Exit message and application termination
- **Example**: `quit`

## Error Handling

### Common Error Responses
- `Error: Task with ID <id> does not exist`
- `Error: Invalid command syntax`
- `Error: Title cannot be empty`
- `Error: Invalid command. Type 'help' for available commands`

### Success Responses
- `Task added with ID: <id>`
- `Task <id> updated successfully`
- `Task <id> deleted successfully`
- `Task <id> marked as complete`
- `Task <id> marked as incomplete`
- `Tasks listed successfully`

## Validation Rules

### Input Validation
- Task IDs must be positive integers
- Task titles must be 1-200 characters
- Task descriptions must be 0-1000 characters
- Status values must be "pending" or "completed"

### Command Validation
- All commands must be recognized
- Required parameters must be provided
- Parameter types must match expected format