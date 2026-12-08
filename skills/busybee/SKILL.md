---
name: busybee
description: >-
  Work with the user's BusyBee.Day workspace over MCP: manage tasks, subtasks,
  projects, sections, sprints, goals, portfolios, documents, databases, forms,
  dashboards, habits, time tracking, calendar events, automations, and daily
  planning. Use whenever the user asks about their BusyBee.Day tasks, schedule,
  projects, documents, or productivity data.
---

# BusyBee.Day MCP Skill

Use the `busybee` MCP server (`https://api.busybee.day/mcp`) to read and update the user's BusyBee.Day workspace. Authentication uses OAuth 2.1 (PKCE) — if the server returns `401`, prompt the user to complete the BusyBee.Day sign-in flow in their client.

## Discovery & Context First

Before creating or modifying items, orient yourself in the workspace:

1. Call `whoami` if you need to confirm the signed-in account, or `get_settings` for timezone and preferences.
2. Call `list_projects` or `search` before creating tasks or documents so you attach them to the right project/section instead of creating duplicates.
3. For team work, check `list_teams` and `list_project_people` before assigning tasks or inviting guests.

## Core Tool Workflows

### Tasks & Planning
- **Inspect work:** `list_tasks`, `get_task`, `list_scheduled_tasks`, `get_spotlight`, `search`.
- **Create & update:** `create_task`, `update_task`, `complete_task`, `bulk_create_tasks`, `bulk_update_tasks`, `move_tasks_to_section`, `reorder_tasks`.
- **Checklists & dependencies:** `add_checklist`, `add_checklist_items`, `update_checklist_item`, `add_task_dependency`, `list_task_dependencies`.
- **Day planner & workload:** `get_focus_time`, `suggest_times`, `reschedule_task`, `reschedule_tasks`, `auto_schedule_planner`, `get_workload`, `list_calendar_events`.

### Projects, Sprints, Goals & Portfolios
- **Projects & sections:** `list_projects`, `get_project`, `create_project`, `list_project_sections`, `create_section`, `post_project_update`, `list_templates`, `create_project_from_template`.
- **Sprints:** `list_sprints`, `get_sprint`, `create_sprint`, `start_sprint`, `complete_sprint`.
- **Goals & portfolios:** `list_goals`, `create_goal`, `set_goal_target`, `post_goal_update`, `list_portfolios`, `create_portfolio`.

### Documents & Databases
- **Documents:** `list_documents`, `get_document`, `create_document`, `update_document`, `list_document_comments`, `add_document_comment`, `list_document_versions`.
- **Databases:** `list_database_fields`, `list_database_rows`, `create_database_rows`, `update_database_rows`, `list_database_views`, `export_database_csv`.

### Time Tracking, Habits & Reporting
- **Time:** `get_timer`, `start_timer`, `stop_timer`, `log_time`, `list_time_entries`, `get_time_report`, `get_timesheet`.
- **Habits:** `list_habits`, `create_habit`, `complete_habit`.
- **Analytics & dashboards:** `get_weekly_analytics`, `get_time_breakdown`, `list_dashboards`, `report_tasks`.

## Safety & Confirmation Rules

- **Confirm destructive actions:** Always ask the user before running irreversible or bulk destructive calls (`delete_task`, `bulk_delete_tasks`, `delete_project`, `delete_document`, `delete_database_rows`, `remove_team_member`).
- **Confirm broad rescheduling:** Before running `auto_schedule_planner` or bulk `reschedule_tasks`, show the proposed plan or confirm the date range first.
- **Respect plan limits & scopes:** If a write tool fails due to scope (`mcp:read` vs `mcp:write`) or plan limits, report the exact error clearly to the user without retrying in a loop.
- **Trash recovery:** If the user deleted a task or project by mistake, check `list_trash` and offer `restore_task`, `restore_project`, or `restore_from_trash`.
