# BusyBee.Day Guidelines

- Always resolve project, section, and task IDs via read/search tools (`list_projects`, `list_tasks`, `search`) before mutating records.
- Ask for explicit user confirmation before executing destructive or bulk delete operations (`delete_task`, `bulk_delete_tasks`, `delete_project`, `delete_document`, `delete_database_rows`, `remove_team_member`).
- Respect the user's timezone from `get_settings` when scheduling tasks, calendar events, or focus blocks.
- Keep summaries concise: group tasks by project or due date and include clear status/priority labels.
