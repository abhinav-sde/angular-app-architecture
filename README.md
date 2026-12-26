# Angular Architecture Lab

Welcome to the Angular Architecture repository. This guide explains the frontend architecture styles implemented in this lab, from component responsibility splits to micro-frontends.

## Table of Contents

### 1. Why Architecture Matters
- 1.1 [What problem does Angular architecture solve?](#11-what-problem-does-angular-architecture-solve)
- 1.2 [How do you choose a style?](#12-how-do-you-choose-a-style)

### 2. Component & Feature Structure
- 2.1 [Smart-Dumb components](#21-smart-dumb-components)
- 2.2 [Core-Shared layout](#22-core-shared-layout)
- 2.3 [Feature-based modules](#23-feature-based-modules)
- 2.4 [Module-based architecture](#24-module-based-architecture)
- 2.5 [Facade pattern](#25-facade-pattern)
- 2.6 [MVVM in Angular](#26-mvvm-in-angular)

### 3. State & Clean Boundaries
- 3.1 [Reactive architecture](#31-reactive-architecture)
- 3.2 [Clean Architecture in Angular](#32-clean-architecture-in-angular)
- 3.3 [Hexagonal Architecture](#33-hexagonal-architecture)

### 4. Scale-Out Frontend
- 4.1 [Micro-frontends](#41-micro-frontends)

### 5. Study Tracks in This Repo
- 5.1 [Topic index](#51-topic-index)

---

## 1. Why Architecture Matters

### 1.1 What problem does Angular architecture solve?
- Large Angular apps fail when every component fetches data, holds state, and renders UI.
- Architecture sets boundaries for features, shared code, and side effects.

### 1.2 How do you choose a style?
- Small app: feature folders plus smart/dumb components.
- Growing app: core/shared + feature modules or standalone routes.
- Multi-team app: micro-frontends only when independent deploy is a real requirement.

[Back to Top](#table-of-contents)

---

## 2. Component & Feature Structure

### 2.1 Smart-Dumb components
- Smart/container components fetch data and handle events.
- Dumb/presentational components receive `@Input` and emit `@Output`.
- See [Smart Dumb](./Smart%20Dumb/README.md).

### 2.2 Core-Shared layout
- **Core**: singleton services, interceptors, guards. Import once.
- **Shared**: reusable UI, pipes, and directives. Import in features as needed.
- See [Core-Shared](./Core-Shared/README.md).

### 2.3 Feature-based modules
- Each feature owns its pages, components, and routes.
- Vertical slices keep product changes local.
- See [Feature-Based](./Feature-Based/README.md).

### 2.4 Module-based architecture
- Classic NgModule grouping: core, shared, layout, and feature modules with lazy routes.
- See [Module-Based](./Module-Based/README.md).

### 2.5 Facade pattern
- A facade hides store or service complexity behind a small API for components.
- See [Facade](./Facade/README.md).

### 2.6 MVVM in Angular
- View binds to a ViewModel. The ViewModel exposes state and commands.
- See [MVVM](./MVVM/README.md).

[Back to Top](#table-of-contents)

---

## 3. State & Clean Boundaries

### 3.1 Reactive architecture
- State flows as streams, often with NgRx or services plus RxJS.
- Components subscribe through the `async` pipe or signals.
- See [Reactive Architecture](./Reactive%20Architecture/README.md).

### 3.2 Clean Architecture in Angular
- Domain and use cases stay independent of Angular UI and HTTP details.
- UI calls use cases. Infrastructure implements repositories.
- See [Clean Architecture](./Clean%20Architecture/README.md).

### 3.3 Hexagonal Architecture
- Ports define what the app needs. Adapters implement HTTP, storage, or mocks.
- See [Hexagonal Architecture](./Hexagonal%20Architecture%20%28Ports%20%26%20Adapters%29/README.md).

[Back to Top](#table-of-contents)

---

## 4. Scale-Out Frontend

### 4.1 Micro-frontends
- Independently built and deployed frontends composed in a shell.
- This lab uses Module Federation: shell, products, orders, and auth remotes.
- See [Micro-Frontend](./Micro-Frontend/README.md).

[Back to Top](#table-of-contents)

---

## 5. Study Tracks in This Repo

### 5.1 Topic index
- Architecture folders listed above.
- [Interview Questions](./Interview-Questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
