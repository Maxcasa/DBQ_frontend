# DBQ Misure di Portata

[![Documentation Only](https://img.shields.io/badge/content-documentation--only-0b6e4f?style=for-the-badge)](./README.md)
[![Platform](https://img.shields.io/badge/platform-web%20%2B%20electron-1f6feb?style=for-the-badge)](./ARCHITECTURE.md)
[![Framework](https://img.shields.io/badge/frontend-AngularJS%201.x-cb3837?style=for-the-badge)](./ARCHITECTURE.md)
[![Offline Mode](https://img.shields.io/badge/offline-supported-8a5cf6?style=for-the-badge)](./ARCHITECTURE.md)

Documentation-only presentation for an internal application used to manage, review, and archive flow-measurement activities.

This publication is intentionally limited to project documentation. No application source code is included in the public-facing repository package described here.

## Overview

DBQ Misure di Portata is a line-of-business application designed to support the operational lifecycle of hydrometric fieldwork and related measurement records. The platform combines a browser-based AngularJS interface with an Electron-based offline distribution, allowing operators to work with campaign sheets, measurements, stations, instruments, operators, and supporting media in both connected and disconnected scenarios.

The current codebase contains the full implementation and remains in its existing repository. This documentation bundle is meant for a separate GitHub repository that presents the project at a professional level without publishing the underlying code.

## Why This Repository Exists

- To present the project scope and architecture without disclosing proprietary implementation details.
- To document the main runtime components, operating modes, and user flows.
- To provide a clean landing page suitable for a personal GitHub profile or portfolio.

## Functional Scope

- Measurement and campaign record management
- Section, river, and station-oriented navigation
- Instrument and component catalog handling
- Operator, authorization, and validation workflows
- Map-driven views and geospatial context
- Photo and attachment handling
- Offline field operation with local persistence and export flows

## Technology Snapshot

| Area | Main choices |
| --- | --- |
| Frontend | AngularJS 1.x, UI-Router, jQuery |
| UI libraries | UIkit, Toastr |
| Mapping | Leaflet |
| Desktop/offline shell | Electron |
| Local service layer | Node.js + Express |
| Offline persistence | SQLite |
| Build tooling | Gulp, npm |

## Architecture At A Glance

```mermaid
flowchart LR
    User[Operator or analyst] --> UI[AngularJS interface]
    UI --> Views[HTML views and routing states]
    UI --> Services[AngularJS services]
    Services --> Online[Authenticated online services]
    Services --> OfflineAPI[Local offline Express service]
    OfflineAPI --> SQLite[(SQLite offline store)]
    OfflineAPI --> Files[Photos and exported ZIP packages]
    Electron[Electron shell] --> UI
```

The application is organized around a modular AngularJS frontend, with controllers, services, directives, and routed views composing the user experience. In offline mode, the UI is opened through Electron and interacts with a local Express service backed by SQLite and a file-based upload/export area.

## Primary User Flows

```mermaid
flowchart TD
    A[User opens application] --> B{Operating mode}
    B -->|Online| C[Browser session with authenticated access]
    B -->|Offline| D[Electron launches offline entry page]
    C --> E[AngularJS route and view selection]
    D --> E
    E --> F[Controller orchestrates user action]
    F --> G[Service performs data request]
    G --> H{Target}
    H -->|Remote backend| I[Business data retrieval or update]
    H -->|Local offline server| J[SQLite read/write, file upload, ZIP export]
    I --> K[Updated UI state]
    J --> K
```

## Repository Contents For The Public Docs Package

- README.md: landing page for the public repository
- ARCHITECTURE.md: deeper explanation of runtime structure and flows
- PUBLISHING.md: practical steps for publishing only documentation to your personal GitHub account

## Notes On Scope And Disclosure

- This package documents the system behavior and architectural shape, not the implementation.
- Internal endpoints, business rules, and source files remain in the private or existing repository.
- Diagrams intentionally operate at component level rather than source-code level.

## Further Reading

- [ARCHITECTURE.md](./ARCHITECTURE.md)
- [PUBLISHING.md](./PUBLISHING.md)