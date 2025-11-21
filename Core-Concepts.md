# Core Concepts

Understanding CodeBake's core concepts will help you make the most of the platform.

## Organizational Hierarchy

CodeBake uses a multi-tenant architecture with the following hierarchy:

```
Accounts
  └── Projects
       └── Phases
            └── Tasks
                 └── Subtasks
```

### Accounts

- Represent companies or organizations
- Contain team members and multiple projects
- Users belong to accounts via account membership with roles
- Account membership is separate from project membership

### Projects

- Belong to accounts
- Have a unique **task prefix** for generating human-readable task identifiers (e.g., "CB-123", "PROJ-42")
- Contain phases and tasks
- Track project status: `planning`, `active`, `on_hold`, `completed`, `archived`
- Automatically create an initial phase on creation

### Phases

- Represent project stages or milestones
- Ordered by position within a project
- Only one phase per project can be `active` at a time
- Phase statuses: `planned`, `active`, `on_hold`, `completed`, `cancelled`
- When completing the last phase, the current board is cleared and the completed phase is shown below

### Tasks

- Individual work items within projects
- Assigned to specific phases
- Have unique identifiers using the project's task prefix (e.g., "CB-1", "CB-2")
- Support task statuses: `todo`, `in_progress`, `review`, `blocked`, `done`, `cancelled`
- Can be assigned to team members
- Support subtasks (one level deep)
- Can have attachments, comments, and labels

### Subtasks

- Child tasks that belong to a parent task
- Automatically inherit the parent's phase
- Have letter suffixes in their identifier (e.g., "CB-1a", "CB-1b")
- Single-level nesting only (subtasks cannot have subtasks)

## Task Workflow

Tasks follow a standard workflow with status transitions:

```
TODO → IN_PROGRESS → REVIEW → DONE
  ↓         ↓           ↓
BLOCKED → (back to IN_PROGRESS)
```

### Task Statuses

- **TODO**: Task is ready to be worked on
- **IN_PROGRESS**: Task is actively being worked on
- **REVIEW**: Task is complete and awaiting review
- **BLOCKED**: Task cannot proceed due to dependencies or issues
- **DONE**: Task is completed
- **CANCELLED**: Task was cancelled and won't be completed

### Moving Tasks

The `move_task_to_next_step` operation transitions tasks through the workflow:
- `TODO` → `IN_PROGRESS`
- `IN_PROGRESS` → `REVIEW`
- `REVIEW` → `DONE`
- `BLOCKED` → `IN_PROGRESS`

## Project Features

### Real-Time Collaboration

- Live Kanban boards with instant updates
- Team presence indicators
- Real-time task updates across all connected clients

### Task Management

- Drag-and-drop task organization
- Keyboard shortcuts for quick actions
- Markdown support in task descriptions and comments
- File attachments via S3-compatible storage
- Task labels for categorization

### Phase Management

- Create and organize project phases
- Activate phases to focus team efforts
- Complete phases when all tasks are done
- Track phase progress and completion

### Activity Tracking

- Automatic activity logging for all changes
- Track task status changes, assignments, and updates
- Phase activation and completion events
- Audit trail for project history

## AI Integration

CodeBake is designed for seamless AI agent integration:

### MCP Tools

- **Bring Your Own Agent (BYOA)**: Connect AI assistants like Cursor, Zed, or custom agents
- **Task Management**: AI agents can create, update, and complete tasks
- **Project Queries**: Agents can retrieve project information and task lists
- **Status Updates**: Automated task status transitions based on code changes

### AI-Friendly Design

- Conversational error messages
- Consistent response formats
- Automatic project lookup by task prefix
- Context-aware operations

Learn more about [MCP Tools](MCP-Tools).

## User Roles and Permissions

### Account Membership

- Users belong to accounts with specific roles
- Roles control access to account-level features
- Separate from project-level permissions

### Project Membership

- Users are added to projects as members
- Project roles: `owner`, `member`
- Owners have full control over project settings
- Members can create and manage tasks

## Best Practices

### Project Organization

1. **Use meaningful task prefixes**: Choose short, memorable prefixes (2-4 characters)
2. **Organize with phases**: Break projects into logical phases or milestones
3. **Keep tasks focused**: Each task should represent a single, completable unit of work
4. **Use subtasks for breakdown**: Break complex tasks into smaller subtasks

### Task Management

1. **Update status regularly**: Keep task statuses current for accurate project tracking
2. **Add descriptions**: Provide context in task descriptions using markdown
3. **Use labels**: Categorize tasks with labels for easy filtering
4. **Assign ownership**: Assign tasks to specific team members for accountability

### Collaboration

1. **Comment on tasks**: Use comments for discussions and updates
2. **Attach relevant files**: Add screenshots, documents, or other files to tasks
3. **Review regularly**: Move tasks to review status when ready for team feedback
4. **Complete phases**: Mark phases as complete to track project progress

---

[← Back to Home](Home) | [Next: MCP Tools →](MCP-Tools)
