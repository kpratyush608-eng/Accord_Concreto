# 🧩 Concerto Visual Node Editor

![React](https://img.shields.io/badge/React-18.0+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Fast_Builds-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Flow](https://img.shields.io/badge/React_Flow-Diagramming-FF0072?style=for-the-badge&logo=react&logoColor=white)

A production-ready, bidirectional graphical editor designed for integration into the **Accord Project Template Playground**. This component provides a seamless visual interface for modeling smart legal contracts, translating interactive graph states directly into Concerto (`.cto`) syntax.

---

## 🎯 Project Vision

To scale the adoption of smart legal contracts, tooling must be accessible to domain experts. This project bridges the gap by offering a stable React Flow component that communicates flawlessly with the existing Monaco text-based editor. 

**Core Objectives:**
* **Two-Way Synchronization:** Ensure neither the visual canvas nor the text state falls out of sync.
* **Domain-Specific Nodes:** Custom UI components tailored for Concerto data types (`Concept`, `Enum`, `Asset`, `Participant`).
* **Robust Error Handling:** Prevent cyclical dependencies and malformed inputs before they compile.

---

## 🚀 Quick Start (Local Development)

This repository currently serves as the standalone sandbox for the visual editor before its injection into the Accord monorepo.

### Prerequisites
Ensure you are running **Node.js v18+**.

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <your-folder-name>
Install dependencies:Bashnpm install
Start the development server:Bashnpm run dev
Navigate to http://localhost:5173 to view the interactive canvas.🧠 Architecture & Bidirectional SyncThis editor is built as an isolated, highly cohesive React component to prevent state-leakage.1. Visual-to-Text (Code Generation)When a user interacts with the canvas (e.g., drops a new node or connects an edge), the React Flow state emits an event. A generator translates this visual graph back into valid .cto syntax, utilizing debouncing to prevent infinite update loops.2. Text-to-Visual (AST Parsing)When a user updates the text in the Monaco editor, the application parses the Concerto .cto text into an Abstract Syntax Tree (AST). An adapter then translates this AST into React Flow's Node and Edge arrays, applying auto-layout algorithms to organize the nodes cleanly.📂 Directory StructurePlaintextsrc/                  
├── App.tsx             # Main entry point & React Flow provider
├── components/         
│   ├── nodes/          # Custom Concerto nodes (ConceptNode, EnumNode, etc.)
│   └── edges/          # Custom connection logic
├── utils/              
│   ├── astParser.ts    # Logic for translating CTO to Graph state
│   └── codeGen.ts      # Logic for translating Graph state to CTO
├── styles/             # Component-specific and global styles
└── main.tsx            # React DOM rendering
🧪 Testing MethodologyBecause this tool deals with legal contracts, data reliability is paramount. This project enforces:Unit Testing (Jest): Extensive coverage for the AST-to-Graph and Graph-to-AST adapter functions to ensure edge cases (orphaned nodes, missing properties) are handled.Component Testing (React Testing Library): Validating that custom nodes render the correct input fields strictly based on their Concerto type.Run the test suite via:Bashnpm run test
🛠️ Available ScriptsCommandDescriptionnpm run devStarts the local Vite development server.npm run buildCompiles TypeScript and creates the production /dist output.npm run lintRuns strict ESLint checks across the codebase.npm run testExecutes the Jest test suite
