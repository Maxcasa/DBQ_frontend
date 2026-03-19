# Architecture Overview

## Purpose

This document summarizes the high-level architecture of DBQ Misure di Portata for documentation and presentation purposes. It is written to explain how the system is structured without publishing implementation details.

## System Context

The application supports the operational management of hydrometric measurement activities. It provides a user interface for browsing and editing domain entities such as sections, measurements, campaign sheets, instruments, operators, and validations. The same frontend supports both connected and disconnected workflows.

## Logical Building Blocks

| Layer | Responsibility | Public description |
| --- | --- | --- |
| Presentation | Screens, forms, tables, map views, notifications | AngularJS single-page interface with routed views |
| UI orchestration | Screen-specific behavior and state transitions | Controllers and directives attached to views |
| Client-side application services | Data loading, updates, exports, authorization checks, file handling | Shared AngularJS services consumed by multiple screens |
| Offline integration layer | Local API endpoints for disconnected operation | Node.js and Express service |
| Local data storage | Structured storage for offline work packages | SQLite database |
| Desktop wrapper | Launches the offline application as a desktop-like experience | Electron shell |

## Runtime Modes

### Online mode

The web interface runs in a browser-oriented context and communicates with authenticated services. The application state is driven by AngularJS modules and UI-Router states. Access control and session handling are surfaced in the frontend layer.

### Offline mode

An Electron process opens the offline entry page and coordinates with a local Express service. That service persists operational data to a SQLite database and handles file-oriented operations such as uploads and ZIP-based exports.

## Module Composition

```mermaid
flowchart TB
    App[AngularJS app module] --> Routing[Routing module]
    App --> Controllers[Controllers module]
    App --> Services[Services module]
    App --> Directives[Directives module]
    App --> Ext[External UI and utility modules]
    Routing --> Views[HTML views]
    Controllers --> Views
    Controllers --> Services
    Directives --> Views
    Ext --> Map[Leaflet integration]
    Ext --> Upload[File upload support]
    Ext --> Notify[Toast notifications]
```

## Representative Navigation Model

The frontend exposes many routed screens, including map-based views, river and section navigation, measurement records, campaign sheets, instruments, interventions, users, authorizations, operators, campaigns, and validation-related pages. The result is a broad operational console rather than a narrow single-purpose interface.

## Offline Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant E as Electron shell
    participant F as AngularJS frontend
    participant O as Offline Express API
    participant S as SQLite store
    participant X as Export package

    U->>E: Launch offline application
    E->>F: Open offline entry page
    U->>F: Browse or update measurement data
    F->>O: Request local data or submit changes
    O->>S: Read or write offline records
    S-->>O: Persisted data
    O-->>F: JSON response
    U->>F: Request export
    F->>O: Build export package
    O->>X: Assemble JSON and attachments
    O-->>F: Return downloadable ZIP
```

## Security And Access Shape

- Session and authorization behavior is enforced in the frontend experience.
- Route access and action visibility depend on user permissions.
- Public documentation should describe the existence of authorization controls, but should not expose internal permission mappings or backend security details.

## Files And Persistence

The offline stack combines structured records and file assets. In practical terms, the platform handles database-backed domain records together with photo or attachment material that may later be bundled into export archives.

## Operational Characteristics

- Designed for data-intensive internal workflows rather than public self-service use
- Supports map-assisted navigation and domain-specific record handling
- Includes offline continuity for field operations and later synchronization or export-oriented workflows
- Uses a modular frontend organization that separates views, controllers, services, and directives

## Suggested Public Positioning

For a public GitHub presentation, the most accurate framing is:

> An internal operational platform for hydrometric measurement management, combining a routed AngularJS frontend, map-centric workflows, and an Electron-supported offline mode backed by a local Node.js and SQLite stack.

That description is specific enough to be credible while remaining safe for a docs-only publication.