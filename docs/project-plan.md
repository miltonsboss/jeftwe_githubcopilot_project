# Task Manager CLI Project Plan

## 1. Project overview
Task Manager CLI is a small Node.js 20+ command-line application for managing personal tasks directly from the terminal with no external dependencies. Users can create, list, update, and delete tasks, then narrow and organize results through filtering (status and priority) and sorting (priority or creation date). Data is stored in memory for the runtime session, making this a focused workshop-friendly project that emphasizes clean architecture, validation, and CLI workflow design.

## 2. User stories
1. As a user, I want to create a task so I can track work I need to do.
   Acceptance criteria:
   - Given a title, description, status, and priority, the app creates a task with a unique id.
   - The app sets `createdAt` and `updatedAt` automatically when the task is created.
   - If status or priority is invalid, the app rejects the request with a clear error message.

2. As a user, I want to list all tasks so I can see my current workload.
   Acceptance criteria:
   - The app displays all in-memory tasks in a readable table-like format.
   - If no tasks exist, the app displays an empty-state message.

3. As a user, I want to update an existing task so I can keep task details current.
   Acceptance criteria:
   - The app updates one or more fields (`title`, `description`, `status`, `priority`) for a task by id.
   - The app updates `updatedAt` whenever any editable field changes.
   - If the task id does not exist, the app shows a not-found message.

4. As a user, I want to delete a task so I can remove tasks I no longer need.
   Acceptance criteria:
   - The app deletes a task by id.
   - After deletion, the task no longer appears in list results.
   - If the id does not exist, the app shows a not-found message.

5. As a user, I want to filter tasks by status or priority so I can focus on specific work.
   Acceptance criteria:
   - The app supports filtering by `status` values (`todo`, `in-progress`, `done`).
   - The app supports filtering by `priority` values (`low`, `medium`, `high`).
   - Filters can be applied independently or together.

6. As a user, I want to sort tasks so I can review tasks in a meaningful order.
   Acceptance criteria:
   - The app sorts by `priority` using explicit rank order (`high`, `medium`, `low`).
   - The app sorts by `createdAt` in ascending or descending order.
   - Sorting is applied after filtering when both are requested.

7. As a user, I want help text so I can learn available commands quickly.
   Acceptance criteria:
   - The app provides a `help` command or default help output.
   - Help text documents command syntax and accepted enum values.

## 3. Data model
- `Task`
  - `id: string`
  - `title: string`
  - `description: string`
  - `status: 'todo' | 'in-progress' | 'done'`
  - `priority: 'low' | 'medium' | 'high'`
  - `createdAt: string` (ISO 8601 timestamp)
  - `updatedAt: string` (ISO 8601 timestamp)

- `TaskInput` (create)
  - `title: string`
  - `description: string`
  - `status: 'todo' | 'in-progress' | 'done'`
  - `priority: 'low' | 'medium' | 'high'`

- `TaskUpdate` (partial update)
  - `title?: string`
  - `description?: string`
  - `status?: 'todo' | 'in-progress' | 'done'`
  - `priority?: 'low' | 'medium' | 'high'`

- `ListOptions`
  - `status?: 'todo' | 'in-progress' | 'done'`
  - `priority?: 'low' | 'medium' | 'high'`
  - `sortBy?: 'priority' | 'createdAt'`
  - `sortDir?: 'asc' | 'desc'`

## 4. File structure
```text
src/
  index.js                 # CLI entry point
  cli/
    parseArgs.js           # Parse argv into command + options
    commands.js            # Command routing and handlers
    output.js              # Console formatting for tables/messages
  domain/
    taskModel.js           # Task shape, enums, and rank helpers
    validators.js          # Input validation and error messages
  services/
    taskService.js         # CRUD + filter + sort business logic
  store/
    taskStore.js           # In-memory task collection and id generation
  utils/
    time.js                # Timestamp utilities
```

## 5. Implementation phases
1. Phase 1: Scaffold CLI and core domain
   - Create `src/index.js` and basic command parser.
   - Define task enums, priority ranking, and validation rules.
   - Add in-memory store with seedless startup state.

2. Phase 2: Implement CRUD operations
   - Implement create, list, update, and delete in `taskService`.
   - Wire CLI commands to service methods.
   - Ensure `createdAt` and `updatedAt` behavior is correct.

3. Phase 3: Add filtering and sorting
   - Add status/priority filters to list flow.
   - Add sorting by priority and creation date with direction support.
   - Verify filter-then-sort order of execution.

4. Phase 4: Improve CLI UX and guardrails
   - Add clear help output and usage examples.
   - Improve error handling for invalid input and missing ids.
   - Refine output formatting for readability.

5. Phase 5: Validate workshop readiness
   - Perform manual command walkthrough for all user stories.
   - Confirm Node.js 20+ compatibility and zero external dependencies.
   - Document known limitations (in-memory data resets on process exit).

## 6. Error handling and input validation conventions
### Error handling conventions
- Use a small, explicit error taxonomy in the service layer:
   - `ValidationError` for malformed or unsupported user input.
   - `NotFoundError` when a task id does not exist.
   - `UsageError` for unknown commands or missing required flags.
- Keep stack traces hidden for expected user-facing errors; print concise, actionable messages instead.
- Return non-zero exit codes for failures:
   - `0` success
   - `1` validation/usage/not-found error
   - `2` unexpected internal error
- Normalize message format for predictable CLI output:
   - `Error: <reason>.`
   - Optional guidance line: `Hint: <example usage>`.
- Handle errors at the CLI boundary (`src/index.js`) so lower layers throw typed errors and remain side-effect free.

### Input validation rules
- General rules:
   - Trim all string inputs before validation.
   - Reject unknown fields for create/update to avoid silent no-op behavior.
   - Treat enum values as case-insensitive at parse time, then normalize to canonical lowercase.
- `id`:
   - Required for update/delete commands.
   - Must match an existing task; otherwise return `NotFoundError`.
- `title`:
   - Required for create.
   - Type must be string.
   - Length: 1-100 characters after trimming.
- `description`:
   - Required for create.
   - Type must be string.
   - Length: 1-1000 characters after trimming.
- `status`:
   - Allowed values: `todo`, `in-progress`, `done`.
   - Optional on update; if provided, must be valid.
- `priority`:
   - Allowed values: `low`, `medium`, `high`.
   - Optional on update; if provided, must be valid.
- List filters and sorting:
   - `status` filter must be one of allowed status values.
   - `priority` filter must be one of allowed priority values.
   - `sortBy` allowed values: `priority`, `createdAt`.
   - `sortDir` allowed values: `asc`, `desc` (default `asc`).
- Update semantics:
   - Require at least one updatable field on update.
   - Only refresh `updatedAt` when at least one field value actually changes.
