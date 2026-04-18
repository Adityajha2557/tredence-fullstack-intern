# HR Workflow Designer — README

## How to Run

Open `hr_workflow_designer.html` directly in any modern browser (Chrome/Firefox/Edge). No build step, no dependencies to install — all libraries are loaded via CDN (React 18, ReactFlow 12, Babel standalone).

---

## Architecture

```
hr_workflow_designer.html
│
├── Mock API Layer (mockApi object)
│   ├── getAutomations()  → returns mock automation definitions
│   └── simulate()        → validates graph, BFS-traverses, returns step log
│
├── Custom Node Components
│   └── WFNode (single polymorphic component)
│       ├── startNode    — entry point, no inbound handle
│       ├── taskNode     — human task with assignee, due date, custom fields
│       ├── approvalNode — role-based approval + auto-approve threshold
│       ├── autoNode     — system action, dynamic param fields from API
│       └── endNode      — completion with summary toggle
│
├── Form Components
│   ├── StartForm / TaskForm / ApprovalForm / AutoForm / EndForm
│   ├── KVEditor — reusable key-value pair editor
│   └── Each form uses controlled inputs, lifting state to the selected node's data
│
├── Canvas Layer (ReactFlow)
│   ├── Drag-and-drop from sidebar palette (dataTransfer API)
│   ├── Node selection → drives right-panel form rendering
│   ├── Edge connections with animated strokes
│   └── Delete key support for nodes/edges
│
└── Sandbox Modal
    ├── Calls mockApi.simulate() with current graph state
    ├── Validates: single start, at least one end, no disconnected nodes
    ├── BFS traversal produces ordered step execution log
    └── Displays per-step status with node type color coding
```

---

## Design Decisions

**Single-file architecture**: The case study requires a prototype, not a production monorepo. Keeping everything in one HTML file eliminates environment setup friction and makes it instantly runnable, which matches the 4–6 hour time-box expectation.

**Polymorphic WFNode**: Instead of five separate node components with duplicated handle and wrapper logic, a single `WFNode` component reads `type` to decide which handles to render and which color/icon to apply. New node types require only a new entry in `NODE_META` and a new form component — the canvas rendering path is zero-change.

**Form-state architecture**: Each form component receives `data` and `onChange` as props. `onChange` propagates the entire data object upward to the ReactFlow node store via `setNodes`. This avoids local form state entirely and keeps the canvas as the single source of truth.

**Mock API abstraction**: `mockApi` is a plain object with Promise-returning methods — identical surface to a real `fetch`-based API. Swapping in real endpoints requires only changing the implementation inside `mockApi`, with zero changes to the calling components.

**BFS simulation**: The sandbox uses BFS from the start node to traverse the graph in execution order. This correctly handles branching workflows (multiple outgoing edges from one node) and detects cycles implicitly via a `visited` set.

**Export/Import**: Full workflow state (nodes + edges) serialized to JSON, enabling workflow sharing and persistence without a backend.

---

## Completed vs. Would Add With More Time

### Completed
- All 5 node types with full configuration forms
- Drag-and-drop palette → canvas
- Node selection → dynamic right-panel form
- Key-value custom field editor
- Dynamic parameter fields for Auto Step (driven by mock API)
- Mock API layer (GET /automations, POST /simulate)
- Workflow sandbox with BFS execution trace + validation errors
- Export/Import JSON
- Delete node (Delete key + button)
- Minimap, zoom controls, fit-view

### Would Add
- **Undo/Redo**: `useNodesState` doesn't include history; would implement a command stack with `immer` patches
- **Visual validation overlays**: highlight nodes with missing required fields directly on the canvas
- **Auto-layout**: dagre-based layout algorithm to auto-arrange nodes after import
- **Node templates**: predefined subgraph patterns (e.g., "standard approval flow") droppable as a unit
- **Backend persistence**: FastAPI endpoint storing workflows in PostgreSQL with versioning
- **Real-time collaboration**: presence indicators via WebSocket / Yjs CRDT

---

## Assumptions

1. "Mock API" is interpreted as in-memory JavaScript functions returning Promises — not a running JSON Server process — since the deliverable is a single-file prototype.
2. Cycles in the graph are not explicitly detected beyond the BFS `visited` guard; a full cycle detection (DFS + coloring) would be added for production.
3. Authentication and persistence are explicitly out of scope per the case study brief.
