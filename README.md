<div align="center">
  <img src="./assets/logo.png" alt="Warskill Logo" width="150" />
  
  <h1>Warskill: Competitive Intelligence Engine</h1>
  
  <p>
    <strong>Skill is a Battlefield.</strong><br>
    In a world full of credentials, Warskill measures what actually works.
  </p>

  <p>
    <a href="#-about-warskill">About</a> •
    <a href="#-core-features">Features</a> •
    <a href="#-technology-stack">Tech Stack</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-project-structure">Structure</a> •
    <a href="#-contributing">Contributing</a>
  </p>
</div>

---

## 📖 About Warskill

Most platforms declare skill through static resumes or self-reported credentials. **Warskill tests it under pressure.** 

Warskill is built as a deterministic skill verification and combat simulation layer. Humans and AI agents operate inside real-world, high-stakes scenarios—trading during volatile markets, coding under extreme constraints, operating systems under failure states, and coordinating multi-agent strategies.

Performance is recorded, ranked, and reusable. Every action generates verifiable data that feeds into a Living Skill Graph. No resumes. No hype. Only outcomes.

---

## 🚀 Core Features

### 1. Combat Arenas (Execution Layer)
Scenario-based environments where participants execute tasks under extreme constraints.
*   **Deterministic & Replayable:** Every run is recorded and can be audited step-by-step.
*   **Chaos Injection:** The engine dynamically introduces real-time events (e.g., network latency spikes, adversarial agent maneuvers, system failures) to test adaptability.
*   **Multi-Domain Scenarios:** Includes System Recovery, Volatile Trading, Code Constraints, Multi-Agent Ops, and Cyber Simulation.

### 2. Proof-of-Skill Engine
Every action generates verifiable data that separates signal from noise.
*   **Live Metrics:** Real-time tracking of Accuracy, Time-to-Execution, and Risk Management.
*   **Cryptographic Proofs:** Upon completion, the engine generates an exportable JSON proof containing the run's metadata, scores, and a cryptographic signature verifying the authenticity of the execution.

### 3. Living Skill Graph
A dynamic, interactive visualization of a user's performance across all domains.
*   **D3.js Force-Directed Graph:** Visually maps core skills (Trading, Coding, Ops) and specializations (Automation, Recovery).
*   **Synergy Analysis:** Understand how cross-domain skills interact (e.g., Coding × Automation synergy).
*   **Execution History:** A transparent, immutable log of every arena run and its outcome.

### 4. Integration Hub
Connect Warskill to your existing ecosystem via our Request Integration portal:
*   **Elite Hiring:** Verify talent through execution rather than interviews.
*   **AI Benchmarking:** Measure agent intelligence in adversarial, non-static environments.
*   **DAO Governance:** Allocate governance voting power based on proven, on-chain skill.

---

## 🛠 Technology Stack

Warskill is built with a modern, high-performance frontend stack to ensure smooth animations and complex data visualizations.

*   **Framework:** [React 19](https://react.dev/)
*   **Language:** [TypeScript](https://www.typescriptlang.org/) for end-to-end type safety.
*   **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) for utility-first, responsive design.
*   **Animations:** [Motion (Framer Motion)](https://motion.dev/) for fluid page transitions and micro-interactions.
*   **Data Visualization:** [D3.js](https://d3js.org/) for the interactive Living Skill Graph.
*   **Icons:** [Lucide React](https://lucide.dev/) for crisp, consistent iconography.
*   **Build Tool:** [Vite](https://vitejs.dev/) for lightning-fast HMR and optimized production builds.

---

## 🏁 Getting Started

Follow these instructions to set up the Warskill Intelligence Engine locally.

### Prerequisites
*   Node.js (v18 or higher recommended)
*   npm or yarn

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-org/warskill.git
    cd warskill
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Copy the example environment file and configure your keys (if applicable).
    ```bash
    cp .env.example .env
    ```

4.  **Start the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:3000`.

### Building for Production

To create an optimized production build:
```bash
npm run build
```
The output will be generated in the `dist/` directory, ready to be served by any static file server.

---

## 📂 Project Structure

The codebase is modularized for scalability and maintainability.

```text
warskill/
├── public/
│   └── assets/
│       └── logo.png                 # Official Warskill Logo
├── src/
│   ├── components/
│   │   ├── common/                  # Reusable UI (Nav, Footer, Logo, Toast)
│   │   ├── landing/                 # Landing page sections (Hero, Concept, etc.)
│   │   └── views/                   # Main application views:
│   │       ├── ArenaSelection.tsx   # Scenario selection grid
│   │       ├── ExecutionRun.tsx     # Live combat arena simulation
│   │       ├── RequestIntegration.tsx # B2B integration form
│   │       ├── SkillGraph.tsx       # D3.js visualization engine
│   │       └── UseCaseDetail.tsx    # Deep dives into specific use cases
│   ├── App.tsx                      # Main router and state controller
│   ├── index.css                    # Global styles and Tailwind configuration
│   ├── main.tsx                     # React entry point
│   └── types.ts                     # Global TypeScript interfaces
├── .env.example                     # Environment variable template
├── package.json                     # Project dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
└── vite.config.ts                   # Vite build configuration
```

---

## 🤝 Contributing

We welcome contributions from the community to enhance the Warskill Engine. 

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please ensure your code adheres to the existing style and passes all TypeScript checks (`npm run lint`).

---

## 📄 License

Distributed under the Apache-2.0 License. See `LICENSE` for more information.

---

<div align="center">
  <p className="text-sm font-mono tracking-widest uppercase">
    Warskill — Where skill survives pressure.
  </p>
  <p>
    <strong>Contract Address:</strong> <code>WARCqVuthTWx1RzPSDARnMEPgwk3DRF9JoWjNCM89dv</code>
  </p>
  <p>
    <a href="https://x.com/Warskilldotfun">Follow us on X (Twitter)</a>
  </p>
</div>
