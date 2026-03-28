# Workgraph Walkthrough

*2026-03-28T14:08:13Z by Showboat 0.6.1*
<!-- showboat-id: 20d74415-5fb3-42ed-ae19-26620c430c3e -->

This walkthrough demonstrates the core features of **workgraph** — a lightweight task coordination graph for humans and AI agents. We'll initialize a project, add tasks with dependencies, inspect the graph, complete work, and see how workgraph tracks progress.

## Initializing a workgraph

Every project starts with `wg init`. This creates a `.workgraph/` directory containing the task graph and configuration.

```bash
cd /tmp/wg-demo && wg init
```

```output
Added .workgraph to .gitignore
Initialized workgraph at .workgraph
Seeded agency with 4 roles and 4 motivations.

No global config found. Run `wg setup` to configure defaults.
```

## Adding tasks

Use `wg add` to create tasks. Each task gets a human-readable ID derived from its title. Use `--after` to declare dependencies between tasks.

```bash
wg add "Design the API"
```

```output
Added task: Design the API (design-the-api)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

```bash
wg add "Implement backend" --after design-the-api
```

```output
Added task: Implement backend (implement-backend)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

```bash
wg add "Implement frontend" --after design-the-api
```

```output
Added task: Implement frontend (implement-frontend)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

```bash
wg add "Write tests" --after implement-backend --after implement-frontend
```

```output
Added task: Write tests (write-tests)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

```bash
wg add "Deploy to production" --after write-tests
```

```output
Added task: Deploy to production (deploy-to-production)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

We've created a small dependency graph: the API design must finish before the backend and frontend can start (in parallel), both must complete before tests, and tests must pass before deployment.

## Visualizing the graph

`wg viz` renders an ASCII dependency tree showing the structure of your tasks.

```bash
wg viz
```

```output
design-the-api  (open)
├→ implement-backend  (open)
│ └→ write-tests  (open) ◀────────────┐
│   └→ deploy-to-production  (open)   │
└→ implement-frontend  (open) ────────┘
```

## Listing and inspecting tasks

`wg list` shows all tasks with their current status. `wg ready` shows only tasks that are unblocked and available for work.

```bash
wg list
```

```output
[ ] design-the-api - Design the API
[ ] implement-frontend - Implement frontend
[ ] write-tests - Write tests
[ ] deploy-to-production - Deploy to production
[ ] implement-backend - Implement backend
```

```bash
wg ready
```

```output
Ready tasks:
  design-the-api - Design the API
```

Only "Design the API" is ready — everything else is blocked by dependencies. Let's look at why a downstream task is blocked.

```bash
wg why-blocked write-tests
```

```output
Task: write-tests
Status: blocked (transitively)

Blocking chain:

write-tests
 \-- blocked by: implement-backend (status: Open)
      \-- blocked by: design-the-api (status: Open) <-- ROOT CAUSE
 \-- blocked by: implement-frontend (status: Open) <-- ROOT CAUSE

Root blockers (actionable now):
  - implement-frontend: Open, unassigned
  - design-the-api: Open, unassigned, ready to start

Summary: write-tests is blocked by 3 tasks; unblock implement-frontend or design-the-api to make progress.
```

## Completing tasks

Let's work through the graph. Use `wg done` to mark a task complete — this automatically unblocks its dependents.

```bash
wg done design-the-api
```

```output
Marked 'design-the-api' as done
Output captured to .workgraph/output/design-the-api
```

```bash
wg ready
```

```output
Ready tasks:
  implement-frontend - Implement frontend
  implement-backend - Implement backend
```

Now both the backend and frontend tasks are ready — they can be worked on in parallel. Let's complete them both.

```bash
wg done implement-backend && wg done implement-frontend
```

```output
Marked 'implement-backend' as done
Output captured to .workgraph/output/implement-backend
Marked 'implement-frontend' as done
Output captured to .workgraph/output/implement-frontend
```

```bash
wg done write-tests && wg done deploy-to-production
```

```output
Marked 'write-tests' as done
Output captured to .workgraph/output/write-tests
Marked 'deploy-to-production' as done
Output captured to .workgraph/output/deploy-to-production
```

## Checking status

`wg status` gives a quick overview of the project. `wg list` confirms all tasks are complete.

```bash
wg status
```

```output
Service: stopped
Coordinator: max=4, executor=claude, model=default, poll=60s

Agents: none

Tasks: 0 in-progress, 0 ready, 0 blocked, 5 done (today: 5)

Recent:
  14:09  Deploy to production [done]
  14:09  Write tests [done]
  14:09  Implement frontend [done]
  14:09  Implement backend [done]
  14:09  Design the API [done]
```

```bash
wg viz --all
```

```output
design-the-api  (done)
├→ implement-backend  (done)
│ └→ write-tests  (done) ◀────────────┐
│   └→ deploy-to-production  (done)   │
└→ implement-frontend  (done) ────────┘
```

## Starting a fresh project with analysis

Let's initialize a new workgraph to demonstrate the analysis and planning tools with active tasks.

```bash
wg init
```

```output
Added .workgraph to .gitignore
Initialized workgraph at .workgraph
Seeded agency with 4 roles and 4 motivations.

No global config found. Run `wg setup` to configure defaults.
```

```bash
wg add "Research competitors" --hours 4 && wg add "Define product requirements" --after research-competitors --hours 6 && wg add "Design database schema" --after define-product-requirements --hours 3 && wg add "Build REST API" --after design-database-schema --hours 8 && wg add "Create UI mockups" --after define-product-requirements --hours 4 && wg add "Implement UI" --after create-ui-mockups --after build-rest-api --hours 10 && wg add "Write documentation" --after implement-ui --hours 3
```

```output
Added task: Research competitors (research-competitors)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Define product requirements (define-product-requirements)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Design database schema (design-database-schema)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Build REST API (build-rest-api)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Create UI mockups (create-ui-mockups)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Implement UI (implement-ui)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
Added task: Write documentation (write-documentation)
Warning: No service running. Tasks won't be dispatched automatically.
  Start the coordinator with: wg service start
```

```bash
wg viz
```

```output
research-competitors  (open)
└→ define-product-requirements  (open)
  ├→ create-ui-mockups  (open)
  │ └→ implement-ui  (open) ◀────────────┐
  │   └→ write-documentation  (open)     │
  └→ design-database-schema  (open)      │
    └→ build-rest-api  (open) ───────────┘
```

```bash
wg critical-path
```

```output
Critical path (6 tasks, estimated 34 hours):

1. [ready] research-competitors (4h)
2. [ready] define-product-requirements (6h) <- blocked by research-competitors
3. [ready] design-database-schema (3h) <- blocked by define-product-requirements
4. [ready] build-rest-api (8h) <- blocked by design-database-schema
5. [ready] implement-ui (10h) <- blocked by build-rest-api
6. [ready] write-documentation (3h) <- blocked by implement-ui

Slack analysis:
  create-ui-mockups: 30h slack (can delay without affecting deadline)
```

```bash
wg bottlenecks
```

```output
Top bottlenecks by transitive impact:

1. research-competitors
   Directly before: 1 tasks
   Transitively before: 6 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: High priority - blocking 86% of project

2. define-product-requirements
   Directly before: 2 tasks
   Transitively before: 5 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: High priority - blocking 71% of project

3. design-database-schema
   Directly before: 1 tasks
   Transitively before: 3 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: High priority - blocking 43% of project

4. build-rest-api
   Directly before: 1 tasks
   Transitively before: 2 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: High priority - blocking 29% of project

5. create-ui-mockups
   Directly before: 1 tasks
   Transitively before: 2 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: High priority - blocking 29% of project

6. implement-ui
   Directly before: 1 tasks
   Transitively before: 1 tasks
   Status: OPEN (not started!)
   RECOMMENDATION: Medium priority - blocking 14% of project

```

The critical path shows the longest chain through the graph at 34 hours, and the bottleneck analysis highlights that `research-competitors` is blocking 86% of the project — making it the highest priority to start.

## Inspecting individual tasks

`wg show` displays full details for a task including its dependencies and metadata.

```bash
wg show implement-ui
```

```output
Task: implement-ui
Title: Implement UI
Status: open

Estimate: 10h

After:
  - create-ui-mockups (open)
  - build-rest-api (open)

Before:
  - write-documentation (open)

Created: 2026-03-28T14:10:32.601963572+00:00
```

## Handling failures and retries

Tasks can fail. Workgraph lets you mark them as failed and retry later.

```bash
wg done research-competitors && wg done define-product-requirements && wg fail design-database-schema --reason "Schema needs rethinking after stakeholder feedback"
```

```output
Marked 'research-competitors' as done
Output captured to .workgraph/output/research-competitors
Marked 'define-product-requirements' as done
Output captured to .workgraph/output/define-product-requirements
Marked 'design-database-schema' as failed (Schema needs rethinking after stakeholder feedback) (retry #1)
Output captured to .workgraph/output/design-database-schema
```

```bash
wg list
```

```output
[x] define-product-requirements - Define product requirements
[x] research-competitors - Research competitors
[ ] write-documentation - Write documentation
[ ] create-ui-mockups - Create UI mockups
[ ] build-rest-api - Build REST API
[ ] implement-ui - Implement UI
[F] design-database-schema - Design database schema
```

```bash
wg retry design-database-schema
```

```output
Reset 'design-database-schema' to open for retry (attempt #2)
```

```bash
wg ready
```

```output
Ready tasks:
  create-ui-mockups - Create UI mockups
  design-database-schema - Design database schema
```

The failed task is now open again and ready for another attempt. Meanwhile, `create-ui-mockups` is also ready — these two can proceed in parallel.

## Service mode

In real usage, `wg service start` runs a background coordinator that automatically spawns AI agents on ready tasks. The coordinator watches for graph changes and dispatches work as tasks become unblocked — no manual claiming needed. Use `wg status` to monitor the service and `wg agents` to see running agents.

## Summary

Workgraph provides:

- **Task management** with dependency tracking (`wg add`, `wg done`, `wg fail`, `wg retry`)
- **Graph visualization** (`wg viz`, `wg tui`)
- **Dependency analysis** (`wg ready`, `wg why-blocked`, `wg critical-path`, `wg bottlenecks`)
- **Automatic agent coordination** via `wg service start`
- **Hour estimates and forecasting** for project planning

All state lives in `.workgraph/` — a git-friendly JSON Lines format that makes it easy to track project evolution alongside your code.
