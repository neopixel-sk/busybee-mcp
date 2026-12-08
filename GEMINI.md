# BusyBee.Day MCP Context

You have access to the user's **BusyBee.Day** workspace through the `busybee` remote MCP server (`https://api.busybee.day/mcp`).

## Recommended Workflow
1. Orient yourself with `whoami`, `list_projects`, `list_tasks`, or `search` before making edits.
2. Use `get_settings` to respect the user's timezone when creating or rescheduling tasks and calendar events.
3. For daily planning, combine `list_tasks`, `list_scheduled_tasks`, `list_calendar_events`, `get_focus_time`, and `suggest_times` before invoking `auto_schedule_planner` or `reschedule_tasks`.
4. Always ask the user for confirmation before deleting tasks, projects, documents, database rows, or team members.
5. For recovery of recently deleted items, inspect `list_trash` and use `restore_task`, `restore_project`, or `restore_from_trash`.
