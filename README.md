# Warskill Official Documentation & Wiki

<div align="center">
  <img src="./assets/logo.png" alt="Warskill Logo" width="200" />
</div>

Welcome to the official Warskill Wiki. This documentation provides a deep dive into the architecture, mechanics, and integration possibilities of the Warskill Intelligence Engine.

---

## 📖 Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [The Execution Engine (Arena)](#the-execution-engine-arena)
3. [Skill Graph Mechanics](#skill-graph-mechanics)
4. [Integration Guide](#integration-guide)
5. [Scenario Design & Combat Arenas](#scenario-design--combat-arenas)
6. [Styling & Design System](#styling--design-system)

---

## 🏗 Architecture Overview

Warskill is built on a modular React 19 architecture designed for high-performance data visualization and real-time state simulation.

### Component Hierarchy
- **`App.tsx`**: The central router. It uses `AnimatePresence` from Framer Motion to handle smooth, state-based view transitions between the landing page, the arena, and the skill graph.
- **View Layer (`src/components/views/`)**: Components like `ExecutionRun` and `SkillGraph` handle complex internal states, simulated real-time data streams, and D3.js rendering.
- **Common Layer (`src/components/common/`)**: Shared UI components (Nav, Footer, Toast notifications) ensuring visual consistency across the platform.

### State Management
The engine relies on React's `useState` for UI state and `useEffect` hooks to drive simulated real-time data streams (e.g., logs and metrics in the Arena). 

---

## ⚡ The Execution Engine (Arena)

The Arena (`ExecutionRun.tsx`) is the heart of Warskill. It simulates a deterministic environment where performance is measured against "Chaos Events."

### Metrics Calculation
During an active run, the engine simulates live metrics:
- **Accuracy**: Calculated based on successful task completion vs. errors. It starts low and climbs as the user "recovers" the system.
- **Risk Level**: A dynamic score reflecting how the participant handles adversarial maneuvers.
- **Time**: Measured in seconds, normalized against the scenario's difficulty.

### The Chaos Loop
The `useEffect` hook in `ExecutionRun.tsx` acts as the game loop. Every 1.5 seconds, it updates metrics and injects logs:
```typescript
const events = [
  "Injecting chaos event: Network Latency Spike",
  "AI Agent #42 attempting adversarial maneuver",
  "Verifying cryptographic proof of execution",
  "System state: Volatile",
  "Analyzing recovery behavior...",
  "Attributing performance to Human-AI squad"
];
```

### Proof Generation
Upon completion, the engine generates a `Proof of Skill` JSON object. This object includes:
- `id`: A unique identifier for the run (e.g., `WS_PROOF_X8F9A`).
- `timestamp`: ISO string of completion.
- `scenario`: The specific arena executed.
- `metrics`: Final scores (Accuracy, Rank, Time, Risk Handling).
- `signature`: A simulated cryptographic hash verifying the authenticity of the data.

Users can export this proof as a `.json` file directly from the browser using the Blob API.

---

## 📊 Skill Graph Mechanics

The Skill Graph (`SkillGraph.tsx`) uses **D3.js Force-Directed Graphs** to map user capabilities dynamically.

### Node Types & Structure
The graph is initialized with an array of nodes:
- **Core Skills (Purple)**: Primary domains like Trading, Coding, and Ops. (`group: 1`)
- **Specializations (Orange)**: Sub-skills like Automation, Recovery, and Chaos Management. (`group: 2`)
- **User Node (White)**: The central anchor point. (`group: 0`)

### Synergy Analysis
The graph calculates "Synergy" by analyzing the links between nodes. For example, a user with high scores in both `Coding` and `Automation` will show a strong synergy link, indicating high efficiency in automated development.

### D3 Integration in React
We use a `useRef` to attach the SVG element and a `useEffect` to initialize the D3 simulation. The simulation applies several forces:
- `d3.forceLink()`: Keeps connected nodes at a specific distance.
- `d3.forceManyBody()`: Applies a negative charge to push nodes apart (preventing overlap).
- `d3.forceCenter()`: Keeps the entire graph centered in the viewport.

---

## 🔌 Integration Guide

Warskill is designed to be integrated into external platforms via REST and WebSockets (simulated via the `RequestIntegration.tsx` form).

### Use Case: Elite Hiring
Organizations can use Warskill to replace traditional technical interviews.
1. **Request Integration**: Use the built-in form to define your project.
2. **Scenario Selection**: Choose or design a scenario relevant to the job role.
3. **Verification**: Receive a signed `Proof of Skill` from the candidate.

### Use Case: DAO Governance
DAOs can weight voting power based on proven skill.
- **Reputation Decay**: Skills must be maintained through regular arena runs.
- **Governance Weighting**: High-skill operators receive higher weights in technical proposals.

---

## 🎮 Scenario Design & Combat Arenas

Every Arena run is based on a `Scenario`. Current scenarios available in `ArenaSelection.tsx` include:

1. **System Recovery (`sys-recovery`)**: Recover a distributed system under adversarial load and network chaos. (Difficulty: Hard)
2. **Volatile Trading (`vol-trading`)**: Execute high-frequency strategies during black swan events. (Difficulty: Extreme)
3. **Code Constraints (`code-constraints`)**: Implement complex algorithms with strict memory and time limits. (Difficulty: Medium)
4. **Multi-Agent Ops (`multi-agent`)**: Coordinate a squad of AI agents to achieve a strategic objective. (Difficulty: Hard)
5. **Cyber Simulation (`cyber-sim`)**: Defend infrastructure against evolving zero-day exploits. (Difficulty: Extreme)
6. **DAO Governance (`dao-governance`)**: Simulate high-stakes governance decisions under pressure. (Difficulty: Medium)

---

## 🎨 Styling & Design System

Warskill uses a custom, dark-themed design system built on top of **Tailwind CSS v4**.

### Color Palette
Defined in `index.css` via CSS variables:
- `--color-warskill-bg`: `#0A0A0F` (Deep space background)
- `--color-warskill-dark`: `#12121A` (Card and container backgrounds)
- `--color-warskill-purple`: `#8B5CF6` (Primary accent, used for core skills and success states)
- `--color-warskill-orange`: `#F97316` (Secondary accent, used for extreme difficulty and warnings)

### Typography
- **Primary Font**: `Inter` (Clean, legible sans-serif for body text and UI elements).
- **Monospace Font**: `JetBrains Mono` (Used for code snippets, logs, and technical data displays).

### Animations
Framer Motion is used extensively:
- `AnimatePresence` for mounting/unmounting views.
- `initial`, `animate`, and `exit` props for smooth fades and slides.
- `viewport={{ once: true }}` for scroll-triggered reveal animations on the landing page.

---

© 2026 WARSKILL INTELLIGENCE ENGINE. ALL RIGHTS RESERVED.
