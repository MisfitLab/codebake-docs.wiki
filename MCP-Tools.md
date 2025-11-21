# MCP Tools

CodeBake provides Model Context Protocol (MCP) tools that allow AI agents to interact with your projects programmatically. This enables seamless integration with AI assistants like Cursor, Zed, and custom agents.

## What are MCP Tools?

MCP (Model Context Protocol) tools are standardized interfaces that allow AI agents to:
- Query project information
- Create and update tasks
- Manage project phases
- Track task progress
- Add comments and collaborate

## Available Tools

### Project Management

#### `projects` - Project Discovery and Details

Query and retrieve project information.

**Actions:**
- `list` - Returns active projects visible to the authenticated user
  - Optional filters: `account_id`, `status`
  - Default status: `active`
  
- `details` - Returns detailed information for a specific project
  - Required: `project_id` (UUID or slug)
  - Optional: `include_tasks` (default: true)
  - Returns: project info, phases, tasks, members, and assignable users

**Example:**
```json
{
  "action": "list",
  "account_id": "account-uuid",
  "status": "active"
}
```

### Task Management

#### `tasks_query` - Task Discovery

Run task discovery queries to find and retrieve task information.

**Actions:**
- `next` - Get the next recommended task for the user
- `assigned` - Get tasks assigned to a specific user
- `list` - List tasks in a project or phase
- `details` - Get detailed information about a specific task

**Parameters:**
- `project_id` - Filter by project
- `phase_id` - Filter by phase
- `assignee_id` - Filter by assignee
- `status` - Filter by task status
- `task_id` or `task_identifier` - For details action
- `response_format` - `concise` or `detailed` (default: concise)

**Example:**
```json
{
  "action": "assigned",
  "assignee_id": "user-id",
  "project_id": "project-uuid"
}
```

#### `tasks_mutate` - Task Mutations

Create, update, and organize tasks.

**Actions:**
- `start` - Start a task (move to IN_PROGRESS)
- `complete` - Complete a task (move to DONE)
- `add` - Create a new task
- `add_subtasks` - Add subtasks to an existing task
- `update` - Update task properties
- `remove` - Delete a task
- `move_next` - Move task to next workflow step
- `move_to_phase` - Move task to a different phase
- `bulk_move` - Move multiple tasks at once

**Example - Create Task:**
```json
{
  "action": "add",
  "project_id": "project-uuid",
  "title": "Implement user authentication",
  "description": "Add login and registration flows",
  "status": "todo",
  "phase_id": "phase-uuid"
}
```

**Example - Move to Next Step:**
```json
{
  "action": "move_next",
  "task_identifier": "CB-123"
}
```

### Comments

#### `comments` - Task Comments

Create, edit, and delete task comments.

**Actions:**
- `add` - Add a new comment to a task
- `edit` - Edit an existing comment
- `delete` - Delete a comment

**Parameters:**
- `task_id` or `task_identifier` - The task to comment on
- `body` or `content` - Comment text (1-10000 characters)
- `comment_id` - For edit/delete actions

**Example:**
```json
{
  "action": "add",
  "task_identifier": "CB-123",
  "body": "This task is blocked by CB-122"
}
```

### Phase Management

#### `phases` - Manage Project Phases

Manage project phases and workflow stages.

**Actions:**
- `list` - List all phases in a project
- `current` - Get the currently active phase
- `add` - Create a new phase
- `update` - Update phase properties
- `complete` - Mark a phase as complete
- `remove` - Delete a phase

**Example:**
```json
{
  "action": "add",
  "project_id": "project-uuid",
  "name": "Development"
}
```

## Task Identifiers

CodeBake uses human-readable task identifiers based on the project's task prefix:

- Format: `{PREFIX}-{NUMBER}` (e.g., "CB-123")
- Subtasks use letter suffixes: `{PREFIX}-{NUMBER}{LETTER}` (e.g., "CB-123a")
- Task prefixes are unique within an account
- MCP tools support automatic project lookup by task identifier

## Response Format

All MCP tools return consistent response envelopes:

```json
{
  "content": "Human-readable message",
  "structuredContent": {
    "task": { /* task object */ },
    "project": { /* project object */ }
  }
}
```

Error responses are conversational and friendly:
```json
{
  "error": "I couldn't find that task. Try using the list_projects tool to see available projects."
}
```

## Authentication

MCP tools require authentication and operate within the context of:
- **User**: The authenticated user making the request
- **Account**: The account context for the operation
- **Scope**: User's access permissions across accounts and projects

## Best Practices

### For AI Agents

1. **Use task identifiers**: Reference tasks by their identifier (e.g., "CB-123") rather than UUID
2. **Check project context**: Use `list` action to find available projects before creating tasks
3. **Provide descriptions**: Always include meaningful descriptions when creating tasks
4. **Update status**: Keep task statuses current by using `move_next` or `update` actions
5. **Add comments**: Document progress and blockers using comments

### For Developers

1. **Consistent naming**: Use clear, descriptive task prefixes for your projects
2. **Organize phases**: Structure projects with logical phases
3. **Leverage automation**: Let AI agents handle routine task updates
4. **Review regularly**: Check AI-created tasks and comments for accuracy

## Integration Examples

### Cursor/Zed Integration

AI assistants can automatically:
- Create tasks when you start working on a feature
- Update task status based on git commits
- Add comments with implementation notes
- Move tasks through the workflow as you code

### Custom Agents

Build custom agents that:
- Monitor code repositories and create tasks for issues
- Sync tasks with external project management tools
- Generate progress reports from task data
- Automate task assignment based on team capacity

## Workflow Automation

### Task Status Transitions

The `move_next` action automatically transitions tasks:
- `TODO` → `IN_PROGRESS`
- `IN_PROGRESS` → `REVIEW`
- `REVIEW` → `DONE`
- `BLOCKED` → `IN_PROGRESS`

### Phase Completion

When completing a phase:
- All tasks must be in final states (`done` or `cancelled`)
- The next planned phase automatically becomes active
- Activity is logged for audit trail

## Error Handling

MCP tools provide helpful error messages:

- **Task not found**: Suggests using `list_projects` to find available projects
- **Invalid status**: Lists valid status values
- **Permission denied**: Explains required permissions
- **Validation errors**: Describes what needs to be fixed

## Rate Limiting

Currently, there are no rate limits on MCP tool usage. However, best practices include:
- Batch operations when possible (use `bulk_move`)
- Cache project/task data to reduce queries
- Use appropriate response formats (`concise` vs `detailed`)

---

[← Back to Core Concepts](Core-Concepts) | [Back to Home](Home)
