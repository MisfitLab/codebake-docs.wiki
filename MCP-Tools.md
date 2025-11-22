# MCP Tools

CodeBake provides Model Context Protocol (MCP) tools that allow AI agents to interact with your projects programmatically. This enables seamless integration with AI assistants like Cursor, Zed, and custom agents.

## What are MCP Tools?

MCP (Model Context Protocol) tools are standardized interfaces that allow AI agents to:
- Query project information
- Create and update tasks
- Manage project phases
- Track task progress
- Add comments and collaborate

**Note:** You do not need to worry about the technical details of these tools. Your AI assistant (like Cursor or Zed) is already trained to use them effectively.

## Available Capabilities

Your AI assistant can perform the following actions on your behalf:

### Project Management
- **List Projects**: Find active projects and their details.
- **Get Project Details**: Retrieve phases, tasks, and members for a specific project.

### Task Management
- **Find Tasks**: Search for tasks by status, assignee, or project.
- **Create Tasks**: Add new tasks with titles, descriptions, and assignments.
- **Update Tasks**: Change status, reassign, or modify task details.
- **Move Tasks**: Transition tasks through the workflow (Todo -> In Progress -> Review -> Done).

### Collaboration
- **Comments**: Add and read comments on tasks.
- **Context**: Understand the project structure and active phase.

## Integration

To use these tools, simply connect your CodeBake account to your AI assistant using the provided MCP server configuration in your project settings.

Once connected, you can ask your AI things like:
- "What tasks are assigned to me?"
- "Create a new task for the login page."
- "Move task CB-123 to Review."
- "Summarize the current phase of the project."

---

[← Back to Core Concepts](Core-Concepts) | [Back to Home](Home)
