<p align="center">
  <img src="https://img.shields.io/badge/NaqshaFlow-PixelForge--AI-blueviolet?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTMgM2g3djdIM3ptMTEgMGg3djdoLTd6TTMgMTRoN3Y3SDN6bTExIDBoN3Y3aC03eiIvPjwvc3ZnPg==&labelColor=1a1a2e" height="40"/>
</p>

<h1 align="center">
  🏗️ NaqshaFlow
</h1>

<p align="center">
  <strong>AI-Powered CASE Tool for UML Architecture & Design</strong><br/>
  <em>From architecture idea → to validated model → to generated code</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />
  <img src="https://img.shields.io/github/last-commit/Lord-Saruman/PixelForge-AI?style=flat-square&color=ff6b6b" />
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-team">Team</a>
</p>

---

## 🎯 Engineering Overview

**NaqshaFlow** is a high-performance, web-based **CASE (Computer-Aided Software Engineering)** environment engineered to bridge the gap between abstract architectural design and concrete implementation. Built around the strict **4+1 Architectural View Model**, it provides a rigorous, constraint-driven modeling surface for complex system topologies.

Unlike traditional drawing tools, NaqshaFlow treats architectural components as **strongly-typed data structures**. This underlying graph-based data model enables advanced capabilities such as real-time semantic validation, Abstract Syntax Tree (AST) parsing for code generation, and complex state synchronization between a local canvas and a normalized PostgreSQL backend.

### 🔧 Core Technical Achievements

- **Complex State Management:** Orchestrates deep, relational canvas states (nodes, edges, multidimensional attributes) using optimized React paradigms, paired with a custom debounced reconciliation layer ensuring 60fps rendering during 1.5s auto-save intervals.
- **Algorithmic Validation Engine:** Implements a multi-pass rules engine that traverses the directed graph of UML elements to enforce strict architectural constraints (e.g., verifying `Interface Segregation`, preventing cyclic inheritance, and validating `Include/Extend` invariants).
- **Code Synthesis Pipeline:** Translates spatial graph relationships into object-oriented class hierarchies, generating production-ready Java and C++ boilerplates complete with visibility modifiers, type bounds, and inheritance structures.
- **Dual-Storage Architecture:** Features a robust offline-first fallback using browser storage, seamlessly failing over from the primary Supabase/PostgreSQL cloud infrastructure without degrading the user experience.

---

## ✨ Features

### 🖼️ Intelligent Canvas Editor
- Drag-and-drop UML elements onto an SVG canvas
- Smart snap-to-grid positioning
- Draw connectors with typed relationships (association, inheritance, composition, etc.)
- Zoom, pan, and keyboard shortcuts (Delete, Escape)
- **Auto-save** with 1.5s debounce — never lose your work

### 🏛️ 4+1 Architectural Views
Every project automatically scaffolds 5 interconnected views:

| View | Purpose | Default Diagram |
|------|---------|----------------|
| **Scenario** | Use cases & actor interactions | Use Case |
| **Logical** | System structure & abstractions | Class |
| **Development** | Module organization | Component / Package |
| **Process** | Runtime behavior & concurrency | Activity / Sequence |
| **Physical** | Deployment topology | Deployment |

### 🧬 Architecture-Aware Templates
Choose from **7 architecture styles** that customize your entire workspace:

`MVC` · `Layered` · `Client-Server` · `Pipe & Filter` · `SOA / Microservices` · `Component-Based` · `Custom`

Each template pre-configures:
- Which diagrams are created per view
- Available palette tools per diagram type
- Optional seed elements and connectors

### ✅ UML Validation Engine
Real-time validation checks with actionable feedback:
- **Generic rules** — missing labels, orphan elements, invalid connectors
- **Class diagram rules** — visibility conventions, naming standards, inheritance constraints
- **Use case rules** — actor/use-case connectivity, include/extend validity
- Severity levels: `🔴 Error` · `🟡 Warning` · `🔵 Info`
- Click-to-locate problematic elements

### 💻 Code Generation
Generate production-ready starter code directly from class diagrams:
- **Java** — class stubs with proper visibility, types, and inheritance
- **C++** — header/implementation stubs with interface patterns
- Download or copy to clipboard

### 📦 Export & Cloud Sync
- Export diagrams as **PNG** or **SVG**
- Authenticated users get automatic **cloud backup** via Supabase Storage
- Export metadata tracked in database for audit trail

### 🎫 Integrated Ticketing System
Built-in issue tracking for team collaboration:
- Submit bug reports, feature requests, and UI issues
- Priority levels: `Low` · `Medium` · `High` · `Critical`
- Threaded replies with staff distinction

### 🔐 Dual-Mode Authentication
- **Cloud Mode** — Full Supabase Auth with persistent storage, RLS-protected
- **Guest Mode** — Instant access with localStorage, no signup required

---

## 🏗️ Architecture

```mermaid
graph TB
    subgraph Client["🖥️ Frontend — React 19 + TypeScript"]
        A[App Router] --> B[Dashboard]
        A --> C[Editor]
        A --> D[Tickets]
        C --> E[Canvas — SVG Renderer]
        C --> F[Shape Palette]
        C --> G[Properties Panel]
        C --> H[Validation Panel]
        C --> I[Code Generation]
        C --> J[Export Dialog]
        C --> K[View Tabs — 4+1]
    end

    subgraph Backend["☁️ Backend — Supabase"]
        L[(PostgreSQL)]
        M[Auth]
        N[Storage]
        O[Row Level Security]
    end

    Client -->|Supabase JS SDK| Backend

    style Client fill:#1a1a2e,stroke:#e94560,color:#fff
    style Backend fill:#0f3460,stroke:#16c79a,color:#fff
```

### Database Schema

```mermaid
erDiagram
    users ||--o{ projects : owns
    projects ||--o{ diagrams : contains
    projects ||--o{ project_members : has
    diagrams ||--o{ elements : holds
    diagrams ||--o{ connectors : holds
    elements ||--o{ attributes : has
    elements ||--o{ methods : has
    projects ||--o{ exports : generates
    projects ||--o{ validation_logs : tracks
    users ||--o{ tickets : submits
    tickets ||--o{ ticket_replies : has
```

---

## 🛠️ Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **UI Framework** | React | 19 |
| **Language** | TypeScript | 5.7 |
| **Build Tool** | Vite | 6 |
| **Routing** | React Router | 7 |
| **Auth & Database** | Supabase | Latest |
| **Storage** | Supabase Storage | — |
| **Security** | Row Level Security (RLS) | — |
| **Styling** | Custom CSS Design System | — |
| **Font** | Inter (Google Fonts) | — |

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** 18+ (LTS recommended)
- **npm** 9+
- A **Supabase** project (optional — guest mode works without it)

### 1. Clone & Install

```bash
git clone https://github.com/Lord-Saruman/PixelForge-AI.git
cd PixelForge-AI
npm install
```

### 2. Configure Environment

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. Set Up Supabase (for Cloud Mode)

1. Create a new [Supabase project](https://supabase.com)
2. Open the **SQL Editor**
3. Run the schema from [`supabase/schema.sql`](supabase/schema.sql)
4. Create a storage bucket named `diagram-exports`
5. Copy your **Project URL** and **Anon Key** into `.env`

### 4. Launch

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) — you're in! 🎉

### 5. Build for Production

```bash
npm run build
npm run preview
```

---

## 📁 Project Structure

```
PixelForge-AI/
├── index.html                    # App entry point
├── package.json                  # Dependencies & scripts
├── vite.config.ts                # Vite configuration
├── tsconfig.json                 # TypeScript config
│
├── src/
│   ├── App.tsx                   # Route definitions
│   ├── main.tsx                  # React DOM mount
│   ├── types.ts                  # Domain models & enums
│   │
│   ├── components/
│   │   ├── Canvas.tsx            # SVG diagram renderer
│   │   ├── ShapePalette.tsx      # Element/connector toolbox
│   │   ├── PropertiesPanel.tsx   # Element inspector
│   │   ├── ValidationPanel.tsx   # UML validation results
│   │   ├── CodeGenPanel.tsx      # Java/C++ code output
│   │   ├── ExportDialog.tsx      # PNG/SVG export
│   │   ├── ViewTabs.tsx          # 4+1 view switcher
│   │   └── ProtectedRoute.tsx    # Auth guard
│   │
│   ├── lib/
│   │   ├── architectureTemplates.ts  # 7 architecture presets
│   │   ├── templateSeeds.ts          # Starter elements per style
│   │   ├── validationEngine.ts       # UML validation rules
│   │   ├── codeGenerator.ts          # Java/C++ code gen
│   │   ├── supabaseClient.ts         # Supabase SDK init
│   │   ├── supabaseData.ts           # Database operations
│   │   └── ticketData.ts             # Ticketing CRUD
│   │
│   ├── pages/
│   │   ├── Login.tsx             # Authentication
│   │   ├── Signup.tsx            # Registration
│   │   ├── Dashboard.tsx         # Project management
│   │   ├── Editor.tsx            # Main design workspace
│   │   └── Tickets.tsx           # Support ticketing
│   │
│   ├── hooks/
│   │   └── AuthProvider.tsx      # Auth context & hooks
│   │
│   └── styles/
│       ├── index.css             # Design system tokens
│       ├── dashboard.css         # Dashboard styles
│       ├── editor.css            # Editor workspace styles
│       └── tickets.css           # Ticketing styles
│
└── supabase/
    └── schema.sql                # Complete database schema
```

---

## 👥 Team

Built with ☕ and late nights by:

| Contributor | Role |
|------------|------|
| **Ameer** | Core Developer |
| **Muhammad Aashir Aslam** | Core Developer |
| **Arsal Saeed** | Developer |

---

## 📝 Notes

- **Guest mode** works fully offline with browser localStorage — no Supabase needed
- **Cloud mode** requires Supabase for authentication, persistent storage, and export tracking
- The `odt_*.html` files are early UI prototypes kept for design reference — the production app is in `src/`

---

<p align="center">
  <sub>Built as a Semester Project for Software Design & Architecture (Spring 2026)</sub><br/>
  <sub>⭐ Star this repo if NaqshaFlow helped you learn software architecture!</sub>
</p>
