# Workgraph Code Walkthrough

*2026-02-25T19:30:14Z by Showboat 0.6.1*
<!-- showboat-id: 3d749275-93cd-42e8-9327-ee38763d2a86 -->

Workgraph is a lightweight work coordination graph for humans and AI agents. It models projects as directed acyclic graphs (DAGs) of tasks with dependencies, then uses a coordinator daemon to automatically dispatch those tasks to AI agents running in parallel.

This walkthrough traces the code from top to bottom: how the binary starts, how the graph is stored and loaded, how tasks are modeled, how the coordinator picks work, how agents get spawned, and how the evolutionary agency system creates and evaluates agent identities.

## 1. Project Structure

The project is a single Rust crate that compiles to a binary called `wg`. Let's look at the top-level layout.

```bash
head -19 Cargo.toml
```

```output
[package]
name = "workgraph"
version = "0.1.0"
edition = "2024"
description = "A lightweight work coordination graph for humans and AI agents"
license = "MIT"
repository = "https://github.com/erikg/workgraph"
homepage = "https://github.com/erikg/workgraph"

[[bin]]
name = "wg"
path = "src/main.rs"

[features]
default = ["matrix-lite"]
matrix = ["dep:matrix-sdk", "dep:futures-util"]
matrix-lite = ["dep:reqwest", "dep:urlencoding"]
llm-tests = []  # gates tests that call Claude CLI
test-support = []  # exposes test helpers for cross-crate use
```

The binary is `wg`. Key dependencies: `clap` for CLI parsing, `petgraph` for graph algorithms, `serde`/`serde_json` for serialization, `chrono` for timestamps, `tokio` for async runtime, and `ratatui`/`crossterm` for the TUI dashboard. Feature flags gate Matrix chat integration.

The source tree breaks into these major areas:

```bash
find src -type f -name '*.rs' | head -5 && echo '...' && find src -type f -name '*.rs' | wc -l | xargs -I{} echo '{} Rust source files total'
```

```output
src/matrix_lite/mod.rs
src/matrix_lite/listener.rs
src/query.rs
src/matrix_commands.rs
src/function_memory.rs
...
127 Rust source files total
```

```bash
echo 'src/main.rs        - CLI entry point (wg binary)' && echo 'src/lib.rs         - Library root, module declarations' && echo 'src/graph.rs       - Core data structures: Task, Node, WorkGraph' && echo 'src/parser.rs      - JSONL load/save with file locking' && echo 'src/config.rs      - Configuration system (TOML)' && echo 'src/query.rs       - Task readiness and project queries' && echo 'src/cycle.rs       - Tarjan SCC cycle detection' && echo 'src/context_scope.rs - Agent context tiers (Clean/Task/Graph/Full)' && echo 'src/models.rs      - AI model registry' && echo 'src/provenance.rs  - Append-only operation log' && echo 'src/federation.rs  - Cross-project agency sharing' && echo 'src/function.rs    - Reusable workflow templates' && echo 'src/agency/        - Evolutionary agent identity system' && echo 'src/service/       - Agent registry, executor config, process mgmt' && echo 'src/commands/      - ~90 CLI subcommand implementations' && echo 'src/tui/           - Interactive terminal dashboard (ratatui)'
```

```output
src/main.rs        - CLI entry point (wg binary)
src/lib.rs         - Library root, module declarations
src/graph.rs       - Core data structures: Task, Node, WorkGraph
src/parser.rs      - JSONL load/save with file locking
src/config.rs      - Configuration system (TOML)
src/query.rs       - Task readiness and project queries
src/cycle.rs       - Tarjan SCC cycle detection
src/context_scope.rs - Agent context tiers (Clean/Task/Graph/Full)
src/models.rs      - AI model registry
src/provenance.rs  - Append-only operation log
src/federation.rs  - Cross-project agency sharing
src/function.rs    - Reusable workflow templates
src/agency/        - Evolutionary agent identity system
src/service/       - Agent registry, executor config, process mgmt
src/commands/      - ~90 CLI subcommand implementations
src/tui/           - Interactive terminal dashboard (ratatui)
```

## 2. The Entry Point: main.rs

Everything starts in `src/main.rs`. The `wg` binary uses `clap`'s derive API to parse a rich CLI with ~90 subcommands. The top-level `Cli` struct defines global flags (`--dir`, `--json`, `--help`) and an enum of `Commands` for every subcommand.

```bash
sed -n '1,39p' src/main.rs
```

```output
#![warn(clippy::redundant_closure)]

use anyhow::Result;
use clap::{CommandFactory, Parser, Subcommand};
use std::path::{Path, PathBuf};

mod commands;
mod tui;

#[derive(Parser)]
#[command(name = "wg")]
#[command(about = "Workgraph - A lightweight work coordination graph")]
#[command(version)]
#[command(disable_help_flag = true)]
#[command(disable_help_subcommand = true)]
struct Cli {
    /// Path to the workgraph directory (default: .workgraph in current dir)
    #[arg(long, global = true)]
    dir: Option<PathBuf>,

    /// Output as JSON for machine consumption
    #[arg(long, global = true)]
    json: bool,

    /// Show help (use --help-all for full command list)
    #[arg(long, short = 'h', global = true)]
    help: bool,

    /// Show all commands in help output
    #[arg(long, global = true)]
    help_all: bool,

    /// Sort help output alphabetically
    #[arg(long, short = 'a', global = true)]
    alphabetical: bool,

    #[command(subcommand)]
    command: Option<Commands>,
}
```

The `Commands` enum is massive — here's a taste of the core task lifecycle commands. Each variant maps to a subcommand like `wg add`, `wg done`, `wg fail`, etc.

```bash
grep -n '^\s*///' src/main.rs | grep -E '(Init|Add a new|Edit an|Mark a task as done|Mark a task as failed|Retry|Claim a task|List tasks|Visualize|Show detailed|Manage the agent service|Spawn an agent|Launch interactive|Quick one-screen)' | head -20
```

```output
43:    /// Initialize a new workgraph in the current directory
46:    /// Add a new task
128:    /// Edit an existing task
191:    /// Mark a task as done
202:    /// Mark a task as failed (can be retried)
224:    /// Retry a failed task (resets to open status)
231:    /// Claim a task for work (sets status to InProgress)
278:    /// List tasks that are ready to work on
312:    /// Visualize the dependency graph (ASCII tree by default)
480:    /// Show detailed information about a single task
700:    /// Spawn an agent to work on a specific task
749:        /// Initialize default config file
930:    /// Manage the agent service daemon
936:    /// Launch interactive TUI dashboard
949:    /// Quick one-screen status overview
1314:    /// Add a new resource
1532:    /// Show detailed info about a peer
1853:    /// - claim <task> - Claim a task for work
1854:    /// - done <task> - Mark a task as done
1855:    /// - fail <task> [reason] - Mark a task as failed
```

The dispatch in `main()` is a straightforward match on the `Commands` enum, calling into the `commands` module. Each subcommand has its own file in `src/commands/`. The `--dir` flag lets you point at any `.workgraph` directory; otherwise it looks in the current directory.

## 3. The Graph Core: graph.rs

The heart of workgraph is the `Task` struct and its container, `WorkGraph`. Let's look at what a task actually is.

```bash
sed -n '70,95p' src/graph.rs
```

```output
/// Task status
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Default)]
#[serde(rename_all = "kebab-case")]
pub enum Status {
    #[default]
    Open,
    InProgress,
    Done,
    Blocked,
    Failed,
    Abandoned,
}

impl std::fmt::Display for Status {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Status::Open => write!(f, "open"),
            Status::InProgress => write!(f, "in-progress"),
            Status::Done => write!(f, "done"),
            Status::Blocked => write!(f, "blocked"),
            Status::Failed => write!(f, "failed"),
            Status::Abandoned => write!(f, "abandoned"),
        }
    }
}

```

A task has six possible statuses. The lifecycle is: `Open` → `InProgress` (when an agent claims it) → `Done` or `Failed` or `Abandoned`. Terminal statuses (`Done`, `Failed`, `Abandoned`) don't block downstream tasks. The `Blocked` status is explicit but mostly computed from dependencies.

Now the `Task` struct itself — it's a rich record with dependencies, estimates, tags, agent assignment, and loop/cycle metadata:

```bash
sed -n '136,234p' src/graph.rs
```

```output
/// A task node.
///
/// A task in the workgraph with dependencies, status, and execution metadata.
///
/// Custom `Deserialize` handles migration from the old `identity` field
/// (`{"role_id": "...", "motivation_id": "..."}`) to the new `agent` field
/// (content-hash string).
#[derive(Debug, Clone, PartialEq, Serialize, Default)]
pub struct Task {
    pub id: String,
    pub title: String,
    /// Detailed description of the task (body, acceptance criteria, etc.)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
    #[serde(default)]
    pub status: Status,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub assigned: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub estimate: Option<Estimate>,
    #[serde(default, skip_serializing_if = "Vec::is_empty", alias = "blocks")]
    pub before: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty", alias = "blocked_by")]
    pub after: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub requires: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub tags: Vec<String>,
    /// Required skills/capabilities for this task
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub skills: Vec<String>,
    /// Input files/context paths needed for this task
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub inputs: Vec<String>,
    /// Expected output paths/artifacts
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub deliverables: Vec<String>,
    /// Actual produced artifacts (paths/references)
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub artifacts: Vec<String>,
    /// Shell command to execute for this task (optional, for wg exec)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub exec: Option<String>,
    /// Task is not ready until this timestamp (ISO 8601 / RFC 3339)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub not_before: Option<String>,
    /// Timestamp when the task was created (ISO 8601 / RFC 3339)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub created_at: Option<String>,
    /// Timestamp when the task status changed to InProgress (ISO 8601 / RFC 3339)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub started_at: Option<String>,
    /// Timestamp when the task status changed to Done (ISO 8601 / RFC 3339)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub completed_at: Option<String>,
    /// Progress log entries
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub log: Vec<LogEntry>,
    /// Number of times this task has been retried after failure
    #[serde(default, skip_serializing_if = "is_zero")]
    pub retry_count: u32,
    /// Maximum number of retries allowed (None = unlimited)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub max_retries: Option<u32>,
    /// Reason for failure or abandonment
    #[serde(skip_serializing_if = "Option::is_none")]
    pub failure_reason: Option<String>,
    /// Preferred model for this task (haiku, sonnet, opus)
    #[serde(skip_serializing_if = "Option::is_none")]
    pub model: Option<String>,
    /// Verification criteria - if set, task requires review before done
    #[serde(skip_serializing_if = "Option::is_none")]
    pub verify: Option<String>,
    /// Agent assigned to this task (content-hash of an Agent in the agency)
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub agent: Option<String>,
    /// Current cycle iteration (0 = first run, incremented on each re-activation)
    #[serde(default, skip_serializing_if = "is_zero")]
    pub loop_iteration: u32,
    /// Configuration for structural cycle iteration (only on cycle header tasks)
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cycle_config: Option<CycleConfig>,
    /// Task is not ready until this timestamp (ISO 8601 / RFC 3339).
    /// Set by loop edges with a delay — prevents immediate dispatch after re-activation.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub ready_after: Option<String>,
    /// When true, the task is paused and will not be dispatched by the coordinator.
    /// The task retains its status and loop state; `wg resume` clears this flag.
    #[serde(default, skip_serializing_if = "is_bool_false")]
    pub paused: bool,
    /// Visibility zone for trace exports. Controls what crosses organizational boundaries.
    /// Values: "internal" (default, org-only), "public" (sanitized sharing),
    /// "peer" (richer view for credentialed peers).
    #[serde(default = "default_visibility", skip_serializing_if = "is_default_visibility")]
    pub visibility: String,
    /// Context scope for prompt assembly: clean, task, graph, full
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub context_scope: Option<String>,
}
```

Key design points:

- **Dependencies are in `after`**: `after: ["task-a", "task-b"]` means "this task comes after task-a and task-b". The inverse (`before`) is also stored for fast lookup.
- **Agent identity**: The `agent` field holds a SHA-256 content hash linking to an Agent in the agency system.
- **Cycle support**: `cycle_config` and `loop_iteration` enable tasks to be part of iterative loops with a max iteration count and optional delays.
- **Context scope**: Controls how much context the spawned agent receives in its prompt — from minimal (`clean`) to everything (`full`).
- **Artifacts tracking**: `inputs` list what a task needs; `deliverables` list what it should produce; `artifacts` track what it actually produced.

The `Node` enum wraps both tasks and resources into a single graph node type:

```bash
sed -n '460,477p' src/graph.rs
```

```output
/// A node in the work graph (task or resource)
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "lowercase")]
#[allow(clippy::large_enum_variant)]
pub enum Node {
    Task(Task),
    Resource(Resource),
}

impl Node {
    pub fn id(&self) -> &str {
        match self {
            Node::Task(t) => &t.id,
            Node::Resource(r) => &r.id,
        }
    }
}

```

The `kind` tag in the JSON (`"kind": "task"` or `"kind": "resource"`) is how the parser discriminates node types. This is a tagged enum in serde terms.

Now let's look at the `WorkGraph` container itself:

```bash
grep -n 'pub struct WorkGraph' src/graph.rs
```

```output
561:pub struct WorkGraph {
```

```bash
sed -n '555,620p' src/graph.rs
```

```output
/// The work graph: a directed task graph with dependency edges and optional loop edges.
///
/// Tasks depend on other tasks via `after`/`blocks` edges. Resources are
/// consumed by tasks via `requires` edges. The graph is persisted as JSONL
/// (one node per line) and supports concurrent readers via atomic writes.
#[derive(Debug, Clone, Default)]
pub struct WorkGraph {
    nodes: HashMap<String, Node>,
    /// Cached cycle analysis. Lazily computed; invalidated on structural mutations.
    cycle_analysis: Option<CycleAnalysis>,
}

impl WorkGraph {
    pub fn new() -> Self {
        Self {
            nodes: HashMap::new(),
            cycle_analysis: None,
        }
    }

    /// Insert a node (task or resource) into the graph.
    pub fn add_node(&mut self, node: Node) {
        self.cycle_analysis = None;
        self.nodes.insert(node.id().to_string(), node);
    }

    /// Look up a node by ID.
    pub fn get_node(&self, id: &str) -> Option<&Node> {
        self.nodes.get(id)
    }

    /// Look up a task by ID, returning `None` if the node is a resource.
    pub fn get_task(&self, id: &str) -> Option<&Task> {
        match self.nodes.get(id) {
            Some(Node::Task(t)) => Some(t),
            _ => None,
        }
    }

    /// Look up a task by ID (mutable), returning `None` if the node is a resource.
    pub fn get_task_mut(&mut self, id: &str) -> Option<&mut Task> {
        self.cycle_analysis = None;
        match self.nodes.get_mut(id) {
            Some(Node::Task(t)) => Some(t),
            _ => None,
        }
    }

    /// Look up a task by ID, returning an error with did-you-mean suggestions if not found.
    pub fn get_task_or_err(&self, id: &str) -> anyhow::Result<&Task> {
        self.get_task(id)
            .ok_or_else(|| self.task_not_found_error(id))
    }

    /// Look up a task by ID (mutable), returning an error with did-you-mean suggestions if not found.
    pub fn get_task_mut_or_err(&mut self, id: &str) -> anyhow::Result<&mut Task> {
        self.cycle_analysis = None;
        let err = self.task_not_found_error(id);
        self.nodes
            .get_mut(id)
            .and_then(|n| match n {
                Node::Task(t) => Some(t),
                _ => None,
            })
            .ok_or(err)
    }
```

The `WorkGraph` is essentially a `HashMap<String, Node>` with a lazily-computed cycle analysis cache. Any structural mutation (`add_node`, `get_task_mut`) invalidates the cache. The did-you-mean error messages give fuzzy suggestions when a task ID is not found — a nice touch for CLI usability.

## 4. Persistence: parser.rs — JSONL with File Locking

The graph is stored as a JSONL file (`.workgraph/graph.jsonl`) — one JSON object per line, one node per line. This format is simple, diffable in git, and append-friendly.

```bash
sed -n '94,133p' src/parser.rs
```

```output
/// Load a work graph from a JSONL file
/// Uses advisory file locking to prevent concurrent access corruption
pub fn load_graph<P: AsRef<Path>>(path: P) -> Result<WorkGraph, ParseError> {
    let lock_path = get_lock_path(&path);
    let _lock = FileLock::acquire(&lock_path)?;

    let file = File::open(path)?;
    let reader = BufReader::new(file);
    let mut graph = WorkGraph::new();

    for (line_num, line) in reader.lines().enumerate() {
        let line = line?;
        let trimmed = line.trim();
        if trimmed.is_empty() || trimmed.starts_with('#') {
            continue;
        }
        // Skip legacy Actor nodes (removed in actor-system cleanup)
        if let Ok(v) = serde_json::from_str::<serde_json::Value>(trimmed)
            && v.get("kind").and_then(|k| k.as_str()) == Some("actor")
        {
            continue;
        }
        let node: Node = serde_json::from_str(trimmed).map_err(|e| ParseError::Json {
            line: line_num + 1,
            source: e,
        })?;
        let node_id = node.id().to_string();
        if graph.get_node(&node_id).is_some() {
            eprintln!(
                "Warning: duplicate node ID '{}' at line {} (overwriting previous definition)",
                node_id,
                line_num + 1
            );
        }
        graph.add_node(node);
    }

    Ok(graph)
    // Lock is automatically released when _lock goes out of scope
}
```

Key details:

1. **File locking**: Uses Unix `flock()` (advisory lock) via a `FileLock` RAII guard. The lock is released on drop, so it's safe even if parsing panics.
2. **Backward compatibility**: Legacy "actor" nodes are silently skipped. Comments (`#`) and blank lines are ignored.
3. **Duplicate handling**: Last-wins semantics — if the same ID appears twice, the later definition wins (with a warning).
4. **Error reporting**: JSON parse errors include the line number for debugging.

Saving is equally careful — it writes to a temp file, fsyncs, and atomically renames:

```bash
sed -n '135,184p' src/parser.rs
```

```output
/// Save a work graph to a JSONL file
/// Uses advisory file locking and atomic write (temp file + rename) to
/// prevent data loss on crash.
pub fn save_graph<P: AsRef<Path>>(graph: &WorkGraph, path: P) -> Result<(), ParseError> {
    let path = path.as_ref();
    let lock_path = get_lock_path(path);
    let _lock = FileLock::acquire(&lock_path)?;

    // Write to a temporary file in the same directory, then atomically rename.
    // This ensures a crash mid-write leaves the original file intact.
    let parent = path.parent().unwrap_or(Path::new("."));
    let tmp_path = parent.join(format!(".graph.tmp.{}", std::process::id()));

    let result = (|| -> Result<(), ParseError> {
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .truncate(true)
            .open(&tmp_path)?;

        for node in graph.nodes() {
            let json =
                serde_json::to_string(node).map_err(|e| ParseError::Json { line: 0, source: e })?;
            writeln!(file, "{}", json)?;
        }

        file.flush()?;
        #[cfg(unix)]
        {
            use std::os::unix::io::AsRawFd;
            // fsync to ensure data is on disk before rename
            let rc = unsafe { libc::fsync(file.as_raw_fd()) };
            if rc != 0 {
                return Err(ParseError::Io(std::io::Error::last_os_error()));
            }
        }

        Ok(())
    })();

    if result.is_ok() {
        std::fs::rename(&tmp_path, path)?;
    } else {
        // Clean up temp file on failure
        let _ = std::fs::remove_file(&tmp_path);
    }

    result
    // Lock is automatically released when _lock goes out of scope
}
```

The write-to-temp-then-rename pattern is crash-safe: if the process dies mid-write, the original `graph.jsonl` is untouched. The `fsync()` call ensures data is on disk before the rename. This is the same technique databases use for WAL checkpointing.

## 5. Configuration: config.rs

Configuration uses a layered TOML system with global (`~/.workgraph/config.toml`) and local (`.workgraph/config.toml`) files, deep-merged with local overriding global.

```bash
sed -n '14,44p' src/config.rs
```

```output
/// Main configuration structure
#[derive(Debug, Clone, Serialize, Deserialize, Default)]
pub struct Config {
    /// Agent configuration
    #[serde(default)]
    pub agent: AgentConfig,

    /// Coordinator configuration
    #[serde(default)]
    pub coordinator: CoordinatorConfig,

    /// Project metadata
    #[serde(default)]
    pub project: ProjectConfig,

    /// Help display configuration
    #[serde(default)]
    pub help: HelpConfig,

    /// Agency (evolutionary identity) configuration
    #[serde(default)]
    pub agency: AgencyConfig,

    /// Log configuration
    #[serde(default)]
    pub log: LogConfig,

    /// Replay configuration
    #[serde(default)]
    pub replay: ReplayConfig,
}
```

```bash
sed -n '200,267p' src/config.rs
```

```output
/// Coordinator-specific configuration
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CoordinatorConfig {
    /// Maximum number of parallel agents
    #[serde(default = "default_max_agents")]
    pub max_agents: usize,

    /// Poll interval in seconds (used by standalone coordinator command)
    #[serde(default = "default_coordinator_interval")]
    pub interval: u64,

    /// Background poll interval in seconds for the service daemon safety net.
    /// The daemon runs a coordinator tick on this slow interval even without
    /// receiving any GraphChanged IPC events. Catches manual edits, lost events,
    /// or external tools modifying the graph. Default: 60s.
    #[serde(default = "default_poll_interval")]
    pub poll_interval: u64,

    /// Executor to use for spawned agents
    #[serde(default = "default_executor")]
    pub executor: String,

    /// Model to use for spawned agents (e.g., "opus-4-5", "sonnet", "haiku")
    /// Overrides agent.model when set. Can be further overridden by CLI --model.
    #[serde(default)]
    pub model: Option<String>,

    /// Default context scope for spawned agents (clean, task, graph, full).
    /// Overridden by role.default_context_scope and task.context_scope.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub default_context_scope: Option<String>,

    /// Hard timeout for spawned agents (e.g., "30m", "1h", "90s").
    /// Wraps the agent invocation with the `timeout` command.
    /// Default: "30m". Set to empty string to disable.
    #[serde(default = "default_agent_timeout")]
    pub agent_timeout: String,
}

fn default_max_agents() -> usize {
    4
}

fn default_coordinator_interval() -> u64 {
    30
}

fn default_poll_interval() -> u64 {
    60
}

fn default_agent_timeout() -> String {
    "30m".to_string()
}

impl Default for CoordinatorConfig {
    fn default() -> Self {
        Self {
            max_agents: default_max_agents(),
            interval: default_coordinator_interval(),
            poll_interval: default_poll_interval(),
            executor: default_executor(),
            model: None,
            default_context_scope: None,
            agent_timeout: default_agent_timeout(),
        }
    }
}
```

The coordinator defaults: up to 4 parallel agents, 60-second poll interval, 30-minute timeout per agent, using the `claude` executor. The merge logic is a recursive deep-merge of TOML tables:

```bash
sed -n '420,437p' src/config.rs
```

```output
/// Deep-merge two TOML values. For (Table, Table) pairs, recursively merge
/// with `local` keys overriding `global`. For all other cases, `local` wins.
pub fn merge_toml(global: toml::Value, local: toml::Value) -> toml::Value {
    match (global, local) {
        (toml::Value::Table(mut g), toml::Value::Table(l)) => {
            for (key, local_val) in l {
                let merged = if let Some(global_val) = g.remove(&key) {
                    merge_toml(global_val, local_val)
                } else {
                    local_val
                };
                g.insert(key, merged);
            }
            toml::Value::Table(g)
        }
        (_global, local) => local,
    }
}
```

## 6. Task Readiness: query.rs

The query module answers the central question: **which tasks are ready for work?** A task is ready when all its `after` dependencies have reached a terminal status (done, failed, or abandoned), it's not paused, and its time constraints (`not_before`, `ready_after`) have passed.

```bash
sed -n '1,30p' src/query.rs
```

```output
use crate::graph::{CycleAnalysis, Status, Task, WorkGraph};
use chrono::{DateTime, Utc};
use serde::Serialize;
use std::collections::{HashMap, HashSet};
use std::path::Path;

/// Check if a task is past its not_before and ready_after timestamps (or has no timestamps)
pub fn is_time_ready(task: &Task) -> bool {
    let now = Utc::now();

    // Check not_before
    if let Some(timestamp) = &task.not_before
        && let Ok(not_before) = timestamp.parse::<DateTime<Utc>>()
        && now < not_before
    {
        return false;
    }
    // Invalid timestamp = treat as ready (don't block)

    // Check ready_after (set by loop edges with delays)
    if let Some(timestamp) = &task.ready_after
        && let Ok(ready_after) = timestamp.parse::<DateTime<Utc>>()
        && now < ready_after
    {
        return false;
    }
    // Invalid timestamp = treat as ready (don't block)

    true
}
```

```bash
grep -n 'pub fn ready_tasks\b' src/query.rs
```

```output
248:pub fn ready_tasks(graph: &WorkGraph) -> Vec<&Task> {
```

```bash
sed -n '248,290p' src/query.rs
```

```output
pub fn ready_tasks(graph: &WorkGraph) -> Vec<&Task> {
    graph
        .tasks()
        .filter(|task| {
            // Must be open
            if task.status != Status::Open {
                return false;
            }
            // Must not be paused
            if task.paused {
                return false;
            }
            // Must be past not_before timestamp
            if !is_time_ready(task) {
                return false;
            }
            // All blockers must be terminal (done, failed, or abandoned)
            task.after.iter().all(|blocker_id| {
                graph
                    .get_task(blocker_id)
                    .map(|t| t.status.is_terminal())
                    .unwrap_or(true) // If blocker doesn't exist, treat as unblocked
            })
        })
        .collect()
}

/// Check whether a single after dependency is satisfied (terminal).
///
/// Handles both local and remote (`peer:task-id`) references.
/// For remote refs, resolves via federation config using IPC or direct file access.
pub fn is_blocker_satisfied(
    blocker_id: &str,
    graph: &WorkGraph,
    workgraph_dir: Option<&Path>,
) -> bool {
    if let Some((peer_name, remote_task_id)) = crate::federation::parse_remote_ref(blocker_id) {
        // Cross-repo dependency
        let Some(wg_dir) = workgraph_dir else {
            return false; // Can't resolve without workgraph dir; treat as blocked
        };
        let remote = crate::federation::resolve_remote_task_status(peer_name, remote_task_id, wg_dir);
        remote.status.is_terminal()
```

A task is ready when: it's `Open`, not paused, past its time gates, and all its `after` dependencies are terminal. Note the graceful handling: if a blocker doesn't exist, it's treated as unblocked (don't let orphaned references deadlock the system). Cross-repo dependencies are also supported via federation.

## 7. Cycle Detection: cycle.rs

Real projects aren't always DAGs. Workgraph supports structural cycles (iterative loops) via Tarjan's strongly connected component algorithm.

```bash
sed -n '1,76p' src/cycle.rs
```

```output
//! Cycle detection and loop analysis for directed graphs.
//!
//! This module provides standalone cycle detection algorithms that can be used
//! independently of workgraph's graph structures. The primary algorithms are:
//!
//! 1. **Tarjan's SCC** — finds all strongly connected components in O(V+E) time.
//!    Uses an iterative implementation to avoid stack overflow on large graphs.
//!    Reference: Tarjan, "Depth-First Search and Linear Graph Algorithms," SIAM 1972.
//!
//! 2. **Havlak's Loop Nesting Forest** — identifies loop headers and nesting
//!    structure for both reducible and irreducible loops.
//!    Reference: Havlak, "Nesting of Reducible and Irreducible Loops," TOPLAS 1997.
//!    Complexity fix: Ramalingam, "Identifying Loops in Almost Linear Time," TOPLAS 1999.
//!
//! 3. **Incremental Cycle Detection** — detects whether adding a single edge
//!    creates a cycle, and if so identifies the cycle members, without
//!    recomputing the entire graph. O(affected nodes) per edge insertion.
//!
//! 4. **Cycle Metadata Extraction** — given detected cycles, extracts member
//!    tasks, header task, nesting depth, and iteration state for workgraph
//!    integration.
//!
//! # Graph Representation
//!
//! All algorithms operate on a directed graph represented as an adjacency list:
//! `HashMap<NodeId, Vec<NodeId>>` where each key maps to its successors.
//! This is independent of workgraph's internal data structures so the module
//! can be tested in isolation.

use std::collections::{HashMap, HashSet, VecDeque};

/// A node identifier. Using usize for efficiency; callers map their own IDs.
pub type NodeId = usize;

// ─────────────────────────────────────────────────────────────────────────────
// 1. Tarjan's SCC Algorithm (Iterative)
// ─────────────────────────────────────────────────────────────────────────────

/// A strongly connected component: a maximal set of nodes where every node
/// is reachable from every other node.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Scc {
    /// The node IDs in this SCC, in no particular order.
    pub members: Vec<NodeId>,
}

/// Finds all strongly connected components in a directed graph using
/// Tarjan's algorithm.
///
/// Uses an **iterative** DFS to avoid stack overflow on large graphs.
/// Based on Tarjan (1972) with the iterative transformation from
/// Pearce (2016).
///
/// # Arguments
/// * `num_nodes` — total number of nodes (IDs are 0..num_nodes)
/// * `adj` — adjacency list: adj[u] = list of successors of u
///
/// # Returns
/// All SCCs in reverse topological order of the condensation DAG.
/// Each SCC with >1 member contains at least one cycle.
/// Single-node SCCs may or may not have self-loops.
///
/// # Complexity
/// * Time: O(V + E)
/// * Space: O(V)
///
/// # Example
/// ```
/// use workgraph::cycle::tarjan_scc;
///
/// // Graph: 0 → 1 → 2 → 0 (a 3-node cycle)
/// let adj = vec![vec![1], vec![2], vec![0]];
/// let sccs = tarjan_scc(3, &adj);
/// assert_eq!(sccs.len(), 1);
/// assert_eq!(sccs[0].members.len(), 3);
/// ```
```

The cycle module is designed as a standalone library — it operates on raw adjacency lists (`Vec<Vec<NodeId>>`), not workgraph types. This makes it independently testable. The algorithms are iterative (no recursion) to handle arbitrarily large graphs without stack overflow.

Cycles in workgraph model iterative processes: implement → test → fix → re-test. A cycle header task has a `cycle_config` with `max_iterations`, and the coordinator re-activates the cycle after each pass until convergence or the iteration limit.

## 8. Context Scopes: How Much Does an Agent Know?

When the coordinator spawns an agent, it assembles a prompt. How much context goes into that prompt is controlled by the context scope system.

```bash
sed -n '1,50p' src/context_scope.rs
```

```output
//! Context scope for controlling how much context an agent receives in its prompt.
//!
//! Each tier is a strict superset of the one below:
//! - `Clean`: Bare executor — no wg CLI instructions
//! - `Task`: Task-aware — standard default with wg workflow instructions
//! - `Graph`: Graph-aware — adds project description, 1-hop neighborhood, status summary
//! - `Full`: System-aware — adds full graph summary, CLAUDE.md, system preamble

use std::fmt;
use std::str::FromStr;

/// Context scope controlling how much context an agent receives.
///
/// Variants are ordered from least to most context. The derived `PartialOrd`/`Ord`
/// follows variant declaration order, enabling `scope >= ContextScope::Task` checks.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum ContextScope {
    Clean,
    Task,
    Graph,
    Full,
}

impl FromStr for ContextScope {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.to_lowercase().as_str() {
            "clean" => Ok(ContextScope::Clean),
            "task" => Ok(ContextScope::Task),
            "graph" => Ok(ContextScope::Graph),
            "full" => Ok(ContextScope::Full),
            _ => Err(format!(
                "Invalid context scope '{}'. Valid values: clean, task, graph, full",
                s
            )),
        }
    }
}

impl fmt::Display for ContextScope {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ContextScope::Clean => write!(f, "clean"),
            ContextScope::Task => write!(f, "task"),
            ContextScope::Graph => write!(f, "graph"),
            ContextScope::Full => write!(f, "full"),
        }
    }
}
```

The four tiers are strictly ordered — `Clean < Task < Graph < Full` — using Rust's derived `PartialOrd`, so the prompt assembly code can use `scope >= ContextScope::Task` checks. The resolution priority is: task-level setting > role default > coordinator config > default (`Task`).

The prompt assembly in `service/executor.rs` uses these scopes to progressively add sections:

- **Clean**: Just the task ID, title, description, and upstream context
- **Task**: + wg workflow instructions, graph patterns, CLI warnings
- **Graph**: + project description, 1-hop dependency neighborhood
- **Full**: + system awareness preamble, complete graph summary, CLAUDE.md content

## 9. The Agency: Evolutionary Agent Identities

This is the most distinctive subsystem. Agents aren't anonymous workers — they have *identities* composed of a **Role** (what they do) and a **Motivation** (why they act). These identities evolve over time based on performance.

```bash
sed -n '105,160p' src/agency/types.rs
```

```output
/// A role defines what an agent does: its capabilities, purpose, and track record.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Role {
    pub id: String,
    pub name: String,
    pub description: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub skills: Vec<SkillRef>,
    pub desired_outcome: String,
    pub performance: PerformanceRecord,
    #[serde(default)]
    pub lineage: Lineage,
    /// Default context scope for agents in this role (clean, task, graph, full)
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub default_context_scope: Option<String>,
}

/// A motivation defines why an agent acts: its goals and ethical boundaries.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Motivation {
    pub id: String,
    pub name: String,
    pub description: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub acceptable_tradeoffs: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub unacceptable_tradeoffs: Vec<String>,
    pub performance: PerformanceRecord,
    #[serde(default)]
    pub lineage: Lineage,
}

fn default_executor() -> String {
    "claude".to_string()
}

/// A first-class agent entity: a persistent, reusable, named pairing of a role and a motivation.
///
/// Agent ID = SHA-256(role_id + motivation_id). Performance is tracked at the agent level
/// (distinct from its constituent role and motivation individually). Stored as YAML in
/// `.workgraph/agency/agents/{hash}.yaml`.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Agent {
    pub id: String,
    pub role_id: String,
    pub motivation_id: String,
    pub name: String,
    pub performance: PerformanceRecord,
    #[serde(default)]
    pub lineage: Lineage,
    /// Skills/capabilities this agent has (for task matching)
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub capabilities: Vec<String>,
    /// Hourly rate for cost tracking
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub rate: Option<f64>,
```

An **Agent** is a content-addressed pairing: `id = SHA-256(role_id + motivation_id)`. This means the same role+motivation combo always produces the same agent ID, making deduplication and federation trivial.

The **Lineage** system tracks evolutionary history — every role and motivation knows its parent(s), generation number, and who created it (human or evolver). This enables `wg evolve` to create new variants via mutation (tweak a role's description) or crossover (combine skills from two roles).

Performance tracking is via `PerformanceRecord`, which stores per-task evaluation scores (0.0-1.0). The coordinator uses these when auto-assigning agents to tasks.

Storage is YAML files in `.workgraph/agency/`:

```bash
echo '.workgraph/agency/' && echo '  roles/            - YAML files keyed by content hash' && echo '    {hash}.yaml     - Role definition + performance' && echo '  motivations/      - YAML files keyed by content hash' && echo '    {hash}.yaml     - Motivation definition + performance' && echo '  agents/           - YAML files keyed by SHA-256(role+motivation)' && echo '    {hash}.yaml     - Agent pairing + performance + capabilities'
```

```output
.workgraph/agency/
  roles/            - YAML files keyed by content hash
    {hash}.yaml     - Role definition + performance
  motivations/      - YAML files keyed by content hash
    {hash}.yaml     - Motivation definition + performance
  agents/           - YAML files keyed by SHA-256(role+motivation)
    {hash}.yaml     - Agent pairing + performance + capabilities
```

## 10. The Service Daemon and Coordinator

The coordinator is the brain of automatic task dispatch. It runs as a background daemon (`wg service start`) and periodically ticks to find ready tasks and spawn agents.

```bash
sed -n '1,11p' src/commands/service/mod.rs
```

```output
//! Agent Service Daemon
//!
//! Manages the wg service daemon that coordinates agent spawning, monitoring,
//! and automatic task assignment. The daemon integrates coordinator logic to
//! periodically find ready tasks, spawn agents, and clean up finished agents.
//!
//! Usage:
//!   wg service start [--max-agents N] [--executor E] [--interval S]  # Start with overrides
//!   wg service stop [--force]                                        # Stop the service daemon
//!   wg service status                                                # Show service + coordinator state
//!
```

Each coordinator tick does this sequence:

1. **Clean up dead agents**: Check PIDs, mark dead processes, unclaim their tasks
2. **Count alive agents**: If at `max_agents`, skip spawning
3. **Find ready tasks**: Query the graph (respecting cycles, time gates, pauses)
4. **Auto-assign** (if enabled): Create assignment sub-tasks for unassigned ready tasks
5. **Auto-evaluate** (if enabled): Create evaluation sub-tasks for newly completed tasks
6. **Spawn agents**: For each ready task (up to the parallelism limit), fork a subprocess

Here's the coordinator tick structure:

```bash
sed -n '17,66p' src/commands/service/coordinator.rs
```

```output

/// Result of a single coordinator tick
pub struct TickResult {
    /// Number of agents alive after the tick
    pub agents_alive: usize,
    /// Number of ready tasks found
    pub tasks_ready: usize,
    /// Number of agents spawned in this tick
    pub agents_spawned: usize,
}

/// Clean up dead agents and count alive ones. Returns `None` with an early
/// `TickResult` if the alive count already meets `max_agents`.
fn cleanup_and_count_alive(
    dir: &Path,
    graph_path: &Path,
    max_agents: usize,
) -> Result<Result<usize, TickResult>> {
    // Clean up dead agents: process exited
    let finished_agents = triage::cleanup_dead_agents(dir, graph_path)?;
    if !finished_agents.is_empty() {
        eprintln!(
            "[coordinator] Cleaned up {} dead agent(s): {:?}",
            finished_agents.len(),
            finished_agents
        );
    }

    // Now count truly alive agents (process still running)
    let registry = AgentRegistry::load(dir)?;
    let alive_count = registry
        .agents
        .values()
        .filter(|a| a.is_alive() && is_process_alive(a.pid))
        .count();

    if alive_count >= max_agents {
        eprintln!(
            "[coordinator] Max agents ({}) running, waiting...",
            max_agents
        );
        return Ok(Err(TickResult {
            agents_alive: alive_count,
            tasks_ready: 0,
            agents_spawned: 0,
        }));
    }

    Ok(Ok(alive_count))
}
```

Dead agent detection is pragmatic: check if the PID is still alive using `kill(pid, 0)`. If not, mark the agent dead in the registry and unclaim its task so the coordinator can re-dispatch it.

The daemon communicates via **Unix domain sockets** (IPC). When a command like `wg done` modifies the graph, it sends a `GraphChanged` event to the daemon socket, triggering an immediate coordinator tick rather than waiting for the next poll interval.

## 11. Agent Spawning: From Task to Running Process

When the coordinator decides to spawn an agent, the spawn command assembles a prompt, forks a process, and registers it.

```bash
sed -n '1,5p' src/service/executor.rs && echo '...' && sed -n '16,50p' src/service/executor.rs
```

```output
//! Executor configuration system for spawning agents.
//!
//! Provides configuration loading and template variable substitution for
//! executor configs stored in `.workgraph/executors/<name>.toml`.

...
// --- Prompt section constants for scope-based assembly ---

/// Required Workflow section: wg log/artifact/done/fail instructions + Important bullets.
/// Contains {{task_id}} placeholders for variable substitution.
pub const REQUIRED_WORKFLOW_SECTION: &str = "\
## Required Workflow

You MUST use these commands to track your work:

1. **Log progress** as you work (helps recovery if interrupted):
   ```bash
   wg log {{task_id}} \"Starting implementation...\"
   wg log {{task_id}} \"Completed X, now working on Y\"
   ```

2. **Record artifacts** if you create/modify files:
   ```bash
   wg artifact {{task_id}} path/to/file
   ```

3. **Complete the task** when done:
   ```bash
   wg done {{task_id}}
   wg done {{task_id}} --converged  # Use this if task has loop edges and work is complete
   ```

4. **Mark as failed** if you cannot complete:
   ```bash
   wg fail {{task_id}} --reason \"Specific reason why\"
   ```

## Important
- Run `wg log` commands BEFORE doing work to track progress
- Run `wg done` BEFORE you finish responding
- If the task description is unclear, do your best interpretation\n";
```

Every spawned agent gets a structured prompt telling it exactly how to interact with the workgraph: `wg log` for progress, `wg artifact` for outputs, `wg done` to complete, `wg fail` if it can't. This is injected at `Task` scope and above.

There's also an ethos section injected at `Task+` scope — it tells agents they're not isolated, that the graph is alive, and encourages them to create follow-up tasks when they discover issues:

```bash
sed -n '99,116p' src/service/executor.rs
```

```output
pub const ETHOS_SECTION: &str = "\
## The Graph is Alive

You are not isolated. The graph is a shared medium — artifacts you write are read by other agents, \
tasks you create get dispatched to other agents. You are one node in a living system.

**Your job is not just to complete your task.** It is to leave the system better than you found it:
- Found a bug? `wg add \"Fix: ...\" --after {{task_id}} -d \"Found while working on {{task_id}}\"`
- Documentation wrong? Fix it, or flag it with `wg add`
- Task too large? Decompose it into subtasks
- Follow-up needed? `wg add \"Verify: ...\" --after {{task_id}}`

The coordinator dispatches anything you add. You don't need permission.

**The loop:** spec \u{2192} implement \u{2192} verify \u{2192} improve \u{2192} spec. \
You may be any node. Use `wg context` to see what came before. \
Use `wg add` to create what comes next.\n";

```

This is remarkable: the system instructs agents to be autopoietic — self-maintaining. If an agent finds a bug while working on a task, it can `wg add` a new task and the coordinator will dispatch it. The graph grows organically.

## 12. The Agent Registry

Running agents are tracked in a JSON registry at `.workgraph/service/registry.json`.

```bash
sed -n '24,65p' src/service/registry.rs
```

```output
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, Hash)]
#[serde(rename_all = "kebab-case")]
pub enum AgentStatus {
    /// Agent is starting up
    Starting,
    /// Agent is actively working
    Working,
    /// Agent is idle, waiting for work
    Idle,
    /// Agent is stopping gracefully
    Stopping,
    /// Agent has completed its task
    Done,
    /// Agent failed
    Failed,
    /// Agent is dead (no heartbeat)
    Dead,
}

/// Entry for a single agent in the registry
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AgentEntry {
    /// Unique agent ID (e.g., "agent-7")
    pub id: String,
    /// Process ID of the agent
    pub pid: u32,
    /// Task the agent is working on
    pub task_id: String,
    /// Executor type used (e.g., "claude", "shell")
    pub executor: String,
    /// When the agent was started (ISO 8601)
    pub started_at: String,
    /// Last heartbeat timestamp (ISO 8601)
    pub last_heartbeat: String,
    /// Current status
    pub status: AgentStatus,
    /// Path to the agent's output log file
    pub output_file: String,
    /// Model used for this agent (e.g., "anthropic/claude-opus-4-6")
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub model: Option<String>,
}
```

Each running agent is an entry in the registry with its PID, task assignment, heartbeat timestamp, and output log path. The coordinator uses PIDs to detect dead agents and heartbeats as a secondary check.

## 13. Process Management: Signals and Graceful Shutdown

The service module handles the Unix process lifecycle for agents:

```bash
sed -n '17,71p' src/service/mod.rs
```

```output
/// Check if a process with the given PID is alive.
///
/// Uses `kill(pid, 0)` on Unix to probe without sending a signal.
/// On non-Unix platforms, conservatively assumes the process is alive.
#[cfg(unix)]
pub fn is_process_alive(pid: u32) -> bool {
    unsafe { libc::kill(pid as i32, 0) == 0 }
}

#[cfg(not(unix))]
pub fn is_process_alive(_pid: u32) -> bool {
    true
}

/// Send SIGTERM, wait up to `wait_secs` seconds, then SIGKILL if still alive.
#[cfg(unix)]
pub fn kill_process_graceful(pid: u32, wait_secs: u64) -> anyhow::Result<()> {
    use anyhow::Context;
    use std::thread;
    use std::time::Duration;

    let pid_i32 = pid as i32;

    if !is_process_alive(pid) {
        return Ok(());
    }

    // Send SIGTERM
    if unsafe { libc::kill(pid_i32, libc::SIGTERM) } != 0 {
        let err = std::io::Error::last_os_error();
        if err.raw_os_error() == Some(libc::ESRCH) {
            return Ok(());
        }
        return Err(err).context(format!("Failed to send SIGTERM to PID {}", pid));
    }

    // Wait for process to exit
    for _ in 0..wait_secs {
        thread::sleep(Duration::from_secs(1));
        if !is_process_alive(pid) {
            return Ok(());
        }
    }

    // Still alive, send SIGKILL
    if unsafe { libc::kill(pid_i32, libc::SIGKILL) } != 0 {
        let err = std::io::Error::last_os_error();
        if err.raw_os_error() == Some(libc::ESRCH) {
            return Ok(());
        }
        return Err(err).context(format!("Failed to send SIGKILL to PID {}", pid));
    }

    Ok(())
}
```

The graceful shutdown pattern: SIGTERM → wait → SIGKILL. The ESRCH (no such process) handling is important — the process might die between the alive check and the signal send, and that's fine.

## 14. The IPC Layer: Unix Sockets

The daemon and CLI commands communicate over a Unix domain socket. When a command modifies the graph, it sends a notification so the coordinator reacts immediately rather than waiting for the next poll.

```bash
sed -n '1,40p' src/commands/service/ipc.rs
```

```output
//! IPC protocol: message types and request handlers for the service daemon.

use anyhow::{Context, Result};
use serde::{Deserialize, Serialize};
use std::io::{BufRead, BufReader, Write};
use std::path::Path;
use std::time::Duration;

#[cfg(unix)]
use std::os::unix::net::UnixStream;

use workgraph::config::Config;
use workgraph::graph::{Node, Status, Task};
use workgraph::parser::{load_graph, save_graph};
use workgraph::service::registry::AgentRegistry;

use crate::commands::graph_path;
use super::{CoordinatorState, DaemonConfig, DaemonLogger, ServiceState};

/// IPC Request types
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "cmd", rename_all = "snake_case")]
pub enum IpcRequest {
    /// Spawn a new agent for a task
    Spawn {
        task_id: String,
        executor: String,
        #[serde(default)]
        timeout: Option<String>,
        #[serde(default)]
        model: Option<String>,
    },
    /// List all agents
    Agents,
    /// Kill an agent
    Kill {
        agent_id: String,
        #[serde(default)]
        force: bool,
    },
```

```bash
grep -A2 'GraphChanged' src/commands/service/ipc.rs | head -6
```

```output
    GraphChanged,
    /// Pause the coordinator (no new agent spawns, running agents unaffected)
    Pause,
--
        IpcRequest::GraphChanged => {
            *wake_coordinator = true;
```

The IPC protocol is simple JSON-over-Unix-socket. The key message is `GraphChanged` — when any `wg` command modifies the graph (add, done, fail, etc.), it sends this to the daemon, which sets a flag to run the coordinator tick immediately. Other messages: `Spawn` (delegate agent spawning to the daemon), `Agents` (query running agents), `Kill` (terminate an agent), `Pause`/`Resume` (suspend coordination).

## 15. The On-Disk Layout

Putting it all together, here's what a `.workgraph/` directory looks like:

```bash
cat <<'LAYOUT'
.workgraph/
├── graph.jsonl              # The task graph (one JSON node per line)
├── graph.lock               # Advisory flock file
├── config.toml              # Project configuration
├── federation.yaml          # Remote agency references + peer repos
├── models.yaml              # AI model registry (optional)
├── log/
│   ├── operations.jsonl     # Append-only operation log
│   └── *.jsonl.zst          # Rotated + zstd-compressed archives
├── service/
│   ├── state.json           # Daemon PID, socket path, start time
│   ├── daemon.log           # Daemon output
│   ├── registry.json        # Running agents
│   └── wg.sock              # Unix domain socket
├── executors/
│   └── <name>.toml          # Custom executor configs
├── agency/
│   ├── roles/{hash}.yaml    # Role definitions
│   ├── motivations/{hash}.yaml  # Motivation definitions
│   └── agents/{hash}.yaml   # Agent pairings
├── functions/
│   └── <name>.yaml          # Reusable workflow templates
└── runs/
    └── run-001/             # Replay snapshots
        ├── graph.jsonl
        └── meta.json
LAYOUT
```

```output
.workgraph/
├── graph.jsonl              # The task graph (one JSON node per line)
├── graph.lock               # Advisory flock file
├── config.toml              # Project configuration
├── federation.yaml          # Remote agency references + peer repos
├── models.yaml              # AI model registry (optional)
├── log/
│   ├── operations.jsonl     # Append-only operation log
│   └── *.jsonl.zst          # Rotated + zstd-compressed archives
├── service/
│   ├── state.json           # Daemon PID, socket path, start time
│   ├── daemon.log           # Daemon output
│   ├── registry.json        # Running agents
│   └── wg.sock              # Unix domain socket
├── executors/
│   └── <name>.toml          # Custom executor configs
├── agency/
│   ├── roles/{hash}.yaml    # Role definitions
│   ├── motivations/{hash}.yaml  # Motivation definitions
│   └── agents/{hash}.yaml   # Agent pairings
├── functions/
│   └── <name>.yaml          # Reusable workflow templates
└── runs/
    └── run-001/             # Replay snapshots
        ├── graph.jsonl
        └── meta.json
```

## 16. The Full Data Flow

Let's trace what happens end-to-end when a user runs `wg service start` and adds tasks.

**Phase 1: Initialization**
`wg init` creates `.workgraph/` with an empty `graph.jsonl` and default `config.toml`.

**Phase 2: Task Creation**
`wg add "Implement auth" --after design-spec` parses CLI args, creates a `Task` struct, appends it to `graph.jsonl` as a JSON line, logs the operation to `operations.jsonl`, and sends a `GraphChanged` IPC message to the daemon.

**Phase 3: Coordinator Tick**
The daemon receives `GraphChanged`, runs a coordinator tick:
1. Cleans up dead agents (checks PIDs)
2. Loads `graph.jsonl`, computes ready tasks
3. For each ready task: resolves executor config, builds prompt (with scope and identity), forks a subprocess, registers it in `registry.json`

**Phase 4: Agent Execution**
The spawned agent (e.g., Claude Code) receives its prompt with task details, workflow instructions, and identity. It:
- Runs `wg log task-id "Starting..."` to track progress
- Does the actual work (writes code, etc.)
- Runs `wg artifact task-id path/to/file` for outputs
- Runs `wg done task-id` when finished

**Phase 5: Cascade**
`wg done` marks the task as Done, sends `GraphChanged`. The next coordinator tick discovers that downstream tasks are now unblocked, and spawns agents for them. The graph executes like a pipeline.

**Phase 6: Evaluation (optional)**
If `auto_evaluate` is enabled, the coordinator creates an `eval-{task-id}` task that spawns an evaluator agent. The evaluator reads the task's artifacts and logs, scores the work (0.0-1.0), and records the score in the agency's performance records.

**Phase 7: Evolution (optional)**
`wg evolve` reads all performance data and creates new role/motivation variants via mutation or crossover, retiring underperformers. The next generation of agents may do better.

## 17. The Model Registry: models.rs

Workgraph maintains a registry of AI models with cost, capability, and tier metadata. This enables cost tracking and intelligent model selection.

```bash
sed -n '44,70p' src/models.rs
```

```output
/// A single model in the registry
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ModelEntry {
    /// Model ID in provider/model-name format (e.g. "anthropic/claude-opus-4-6")
    pub id: String,

    /// Provider (e.g. "openrouter", "anthropic", "openai")
    #[serde(default = "default_provider")]
    pub provider: String,

    /// Cost per 1M input tokens (USD)
    pub cost_per_1m_input: f64,

    /// Cost per 1M output tokens (USD)
    pub cost_per_1m_output: f64,

    /// Context window size in tokens
    #[serde(default)]
    pub context_window: u64,

    /// Capability tags (e.g. "coding", "analysis", "creative")
    #[serde(default)]
    pub capabilities: Vec<String>,

    /// Tier classification
    pub tier: ModelTier,
}
```

```bash
grep -c 'ModelEntry {' src/models.rs
```

```output
15
```

The registry ships with 14 default models across providers (Anthropic, OpenAI, Google, DeepSeek, Meta, Qwen) with three tiers: Frontier (highest capability), Mid, and Budget. The coordinator can use this to match model capability to task requirements, and the cost data enables `wg cost` to estimate project expenses.

## 18. Federation: Cross-Project Collaboration

The federation system enables sharing agency entities (roles, motivations, agents) between workgraph instances.

```bash
sed -n '1,44p' src/federation.rs
```

```output
//! Federation: shared logic for transferring agency entities between stores.
//!
//! Both `wg agency pull` and `wg agency push` are thin wrappers around `transfer()`,
//! differing only in which store is source vs. target.

use std::collections::{BTreeMap, HashMap, HashSet};
use std::path::{Path, PathBuf};

use crate::agency::{
    Agent, AgencyStore, EvaluationRef, Lineage, LocalStore, Motivation, PerformanceRecord, Role,
};
use crate::service::is_process_alive;

// ---------------------------------------------------------------------------
// Federation config: named remotes stored in .workgraph/federation.yaml
// ---------------------------------------------------------------------------

/// A named remote agency store reference.
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
pub struct Remote {
    pub path: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub last_sync: Option<String>,
}

/// A peer workgraph instance (another repo with its own .workgraph/).
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
pub struct PeerConfig {
    pub path: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
}

/// Top-level federation.yaml structure.
#[derive(Debug, Clone, Default, serde::Serialize, serde::Deserialize)]
pub struct FederationConfig {
    #[serde(default)]
    pub remotes: BTreeMap<String, Remote>,
    /// Peer workgraph instances for cross-repo communication.
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub peers: BTreeMap<String, PeerConfig>,
}
```

Federation uses content-addressed hashing: since agent IDs are SHA-256(role+motivation), the same logical agent gets the same ID in any project. `wg agency push/pull` transfers entities between stores with automatic deduplication of performance records. Peers allow cross-repo task dependencies (`--after peer:task-id`).

## 19. Trace Functions: Reusable Workflow Patterns

Trace functions are templates extracted from completed task subgraphs. They come in three sophistication levels:

```bash
grep -n 'pub struct TraceFunction' src/function.rs
```

```output
31:pub struct TraceFunction {
```

```bash
sed -n '24,90p' src/function.rs
```

```output

// ---------------------------------------------------------------------------
// Core data structures
// ---------------------------------------------------------------------------

/// A parameterized workflow template extracted from completed traces.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TraceFunction {
    pub kind: String,
    pub version: u32,
    pub id: String,
    pub name: String,
    pub description: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub extracted_from: Vec<ExtractionSource>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub extracted_by: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub extracted_at: Option<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub tags: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub inputs: Vec<FunctionInput>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub tasks: Vec<TaskTemplate>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub outputs: Vec<FunctionOutput>,

    // === Layer 2: Generative topology ===
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub planning: Option<PlanningConfig>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub constraints: Option<StructuralConstraints>,

    // === Layer 3: Adaptive memory ===
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub memory: Option<TraceMemoryConfig>,

    // === Boundary and visibility ===
    #[serde(default)]
    pub visibility: FunctionVisibility,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub redacted_fields: Vec<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ExtractionSource {
    pub task_id: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub run_id: Option<String>,
    pub timestamp: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FunctionInput {
    pub name: String,
    #[serde(rename = "type")]
    pub input_type: InputType,
    pub description: String,
    #[serde(default)]
    pub required: bool,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub default: Option<serde_yaml::Value>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub example: Option<serde_yaml::Value>,
    // Type-specific validation
    #[serde(default, skip_serializing_if = "Option::is_none")]
```

- **v1 (Static)**: Fixed task topology with `{{input.X}}` substitution. Extracted from a completed task subgraph with `wg func extract`.
- **v2 (Generative)**: A planning node decides the task graph at instantiation time. Compared from multiple traces of similar work.
- **v3 (Adaptive)**: Generative + trace memory. The planner learns from past runs and improves over time.

This is how workgraph captures institutional knowledge — a team's best practices become executable templates.

## 20. The TUI Dashboard

Workgraph includes a full terminal UI built on ratatui for interactive monitoring.

```bash
wc -l src/tui/*.rs | tail -1
```

```output
  5636 total
```

```bash
head -30 src/tui/mod.rs
```

```output
pub mod app;
pub mod graph_layout;

use std::io;
use std::path::PathBuf;
use std::time::Duration;

use anyhow::Result;
use crossterm::{
    event::{self, Event, KeyCode, KeyEventKind},
    execute,
    terminal::{EnterAlternateScreen, LeaveAlternateScreen, disable_raw_mode, enable_raw_mode},
};
use ratatui::{
    DefaultTerminal, Frame,
    layout::{Constraint, Direction, Layout, Rect},
    style::{Color, Modifier, Style},
    text::{Line, Span},
    widgets::{Block, Borders, Clear, List, ListItem, ListState, Paragraph, Wrap},
};

use self::app::{App, GraphViewMode, Panel, View};
use self::graph_layout::{CellStyle, render_to_buffer};
use workgraph::AgentStatus;
use workgraph::graph::Status;

/// Interval between data refresh polls
const POLL_TIMEOUT: Duration = Duration::from_millis(250);

/// Run the TUI application
```

5,636 lines of TUI code across three files: the event loop (`mod.rs`), the state machine (`app.rs`), and the DAG rendering engine (`graph_layout.rs`). The TUI provides a split-pane dashboard with tasks on the left and agents on the right, plus a graph explorer view and log viewer.

## 21. Provenance: The Operations Log

Every graph mutation is recorded in an append-only operations log at `.workgraph/log/operations.jsonl`. This enables auditing, replay, and the `wg trace` command.

```bash
grep -n 'pub fn record' src/provenance.rs | head -3
```

```output
78:pub fn record(
```

```bash
sed -n '78,120p' src/provenance.rs
```

```output
pub fn record(
    workgraph_dir: &Path,
    op: &str,
    task_id: Option<&str>,
    actor: Option<&str>,
    detail: serde_json::Value,
    threshold: u64,
) -> Result<()> {
    let entry = OperationEntry {
        timestamp: Utc::now().to_rfc3339(),
        op: op.to_string(),
        task_id: task_id.map(String::from),
        actor: actor.map(String::from),
        detail,
    };
    append_operation(workgraph_dir, &entry, threshold)
}

/// Compress the current operations.jsonl to `<UTC-timestamp>.jsonl.zst`
/// and start a fresh file.
fn rotate(path: &Path, dir: &Path) -> Result<()> {
    let stamp = Utc::now().format("%Y%m%dT%H%M%S%.6fZ");
    let rotated_name = format!("{}.jsonl.zst", stamp);
    let rotated_path = dir.join(&rotated_name);

    // Read the current file and compress it.
    let data = fs::read(path).context("Failed to read operations.jsonl for rotation")?;

    let compressed = zstd::encode_all(data.as_slice(), 3).context("zstd compression failed")?;

    fs::write(&rotated_path, compressed).context("Failed to write rotated compressed file")?;

    // Truncate the original to start fresh.
    File::create(path).context("Failed to truncate operations.jsonl after rotation")?;

    Ok(())
}

/// Read all operations across rotated (compressed) and current files,
/// returned in chronological order (oldest first).
pub fn read_all_operations(workgraph_dir: &Path) -> Result<Vec<OperationEntry>> {
    let dir = log_dir(workgraph_dir);
    if !dir.exists() {
```

The operations log auto-rotates with zstd compression when it hits 10 MB (configurable). Rotated archives use UTC timestamps as filenames. `read_all_operations()` reads both the active log and all rotated archives in chronological order — this powers `wg trace` for full execution history.

## 22. Summary: The Architecture in a Nutshell

Workgraph is a **task graph executor for AI agents**. At its core:

1. **Data model**: Tasks with dependencies stored as JSONL, loaded into an in-memory `HashMap` with cycle analysis.

2. **Persistence**: Atomic write-then-rename with Unix flock advisory locking. Crash-safe, git-friendly.

3. **Coordination**: A background daemon polls for ready tasks, respecting parallelism limits, cycle iteration, and time gates. Communication via Unix sockets.

4. **Agent spawning**: Scope-aware prompt assembly (clean/task/graph/full) with identity injection from the agency system. Agents are forked as subprocesses.

5. **Agency**: An evolutionary identity system where roles (what) and motivations (why) are paired into agents (who), evaluated on performance, and evolved over generations.

6. **Federation**: Content-addressed hashing makes agency entities portable across projects. Peer workgraphs enable cross-repo task dependencies.

7. **Introspection**: Operations log, trace functions, TUI dashboard, graph visualization (ASCII/Mermaid/box-drawing), velocity/forecast/bottleneck analysis.

The result is a system where you describe work as a dependency graph, and AI agents automatically execute it in the right order with the right capabilities, learning and improving as they go.
