# OSS Compass — System Overview

## 1. Overview

OSS Compass is an open-source developer platform that helps
developers understand unfamiliar GitHub repositories and
discover meaningful contribution opportunities.

## 2. System Components

### Frontend

Location: apps/web

Responsible for the user interface, dashboards,
repository exploration and architecture visualization.

### Backend

Location: apps/api

Responsible for application logic, GitHub integration,
repository processing and code analysis.

### Database

PostgreSQL will store repository metadata,
analysis results and related application data.

### Background Processing

Redis and Celery will handle lengthy repository
analysis tasks asynchronously.

## 3. Analysis Engine

The analysis engine will identify:

- Programming languages.
- Frameworks and dependencies.
- Source code structures.
- Modules and relationships.
- Repository architecture.

Tree-sitter will be used for source code parsing.

## 4. Main Application Flow

1. User submits a GitHub repository URL.
2. Backend validates the repository.
3. Repository metadata and files are retrieved.
4. Analysis jobs are scheduled.
5. Analysis results are stored.
6. Frontend displays the results.
7. User explores the repository architecture
   and contribution opportunities.

## 5. Extensibility

The analysis engine will follow a modular design.

New programming language analyzers and analysis
capabilities should be independently extensible.

This will allow external contributors to introduce
new functionality without rewriting the core system.
EOF
