# Quorum Replication System

A full-stack distributed replication system with a live UI dashboard, MongoDB storage, and quorum-based read/write policies.

## Tech Stack
- **Express.js** — Primary server, enforces write/read quorum
- **Node.js** — Waits for quorum acknowledgments
- **MongoDB** — Each replica has its own database
- **HTML/CSS/JS** — Live dashboard UI
- **Shell Scripts** — Manage replica set
- **Git** — Tracks replica topology

## Project Structure
```
quorum-replication/
├── server.js                  # Primary server + quorum logic
├── replica.js                 # Replica node with MongoDB
├── replica-topology.json      # Replica set config (tracked by Git)
├── package.json
├── .gitignore
├── public/
│   └── index.html             # Dashboard UI
└── scripts/
    ├── start-replicas.sh
    └── stop-replicas.sh
```

## Setup & Run

### 1. Install Node.js
Download from https://nodejs.org (LTS version)

### 2. Install MongoDB
Download from https://www.mongodb.com/try/download/community

### 3. Install dependencies
```bash
npm install
```

### 4. Start all nodes (Windows — use 4 terminals)

Terminal 1:
```
set REPLICA_ID=replica-1 && set PORT=3001 && node replica.js
```
Terminal 2:
```
set REPLICA_ID=replica-2 && set PORT=3002 && node replica.js
```
Terminal 3:
```
set REPLICA_ID=replica-3 && set PORT=3003 && node replica.js
```
Terminal 4:
```
node server.js
```

### 5. Open the UI
Go to: http://localhost:3000

## Quorum Policy
| Operation | Quorum | Notes |
|-----------|--------|-------|
| Write | Majority (2 of 3) | Waits for acks |
| Read | 1 replica | Stale reads allowed |
| Delete | Majority (2 of 3) | Confirmed delete |

## Upload to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/quorum-replication.git
git push -u origin main
```
