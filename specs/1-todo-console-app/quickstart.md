# Quickstart: Todo Console App

**Feature**: Todo Console App
**Date**: 2026-01-02
**Status**: Implementation Phase

## Overview

Quickstart guide for the Phase I In-Memory Todo Python Console App. This guide will help you set up and run the application.

## Prerequisites

- Python 3.13+ installed on your system
- Basic knowledge of command-line interface

## Setup

1. Clone the repository (if available) or navigate to the project directory
2. Ensure you have Python 3.13+ installed:
   ```bash
   python --version
   ```

## Running the Application

1. Navigate to the project root directory
2. Run the main application:
   ```bash
   python src/cli/todo_app.py
   ```

## Using the Todo App

Once the application starts, you'll see a command prompt. Available commands:

- `add "title" "description"` - Add a new task
- `view` - View all tasks with their ID and status
- `update <id> "new title" "new description"` - Update task details
- `delete <id>` - Delete a task by ID
- `complete <id>` - Mark task as complete
- `incomplete <id>` - Mark task as incomplete
- `help` - Show available commands
- `quit` or `exit` - Exit the application

### Example Usage

```
> add "Buy groceries" "Milk, bread, eggs"
Task added with ID: 1

> add "Finish report" "Complete the quarterly report"
Task added with ID: 2

> view
ID: 1 | Title: Buy groceries | Status: pending | Description: Milk, bread, eggs
ID: 2 | Title: Finish report | Status: pending | Description: Complete the quarterly report

> complete 1
Task 1 marked as complete

> view
ID: 1 | Title: Buy groceries | Status: completed | Description: Milk, bread, eggs
ID: 2 | Title: Finish report | Status: pending | Description: Complete the quarterly report

> quit
```

## Development

To run the tests:
```bash
python -m pytest tests/
```

To run specific test files:
```bash
python -m pytest tests/unit/test_todo_service.py
```

## Troubleshooting

- If you get a "command not found" error, ensure you're running Python from the correct directory
- If the application crashes, check that you're providing the correct number and type of arguments to commands
- For empty argument errors, ensure you're wrapping text with spaces in quotes