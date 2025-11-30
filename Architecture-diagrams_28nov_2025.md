# 📘 Architecture Diagrams  
## Diagrammes de l’architecture métier et technique — Angular 19/20

Ce document regroupe tous les diagrammes visuels représentant les couches de l’architecture applicative Angular 19/20.  
Chaque section contient :
- un diagramme **Mermaid**
- un diagramme **ASCII** lisible partout

---

# 1. 🎨 Couche UI (Signals)

## Mermaid

```mermaid
flowchart TD

subgraph UI["UI Layer (Signals)"]
    PAGE["PageComponent<br/>orchestration UI"]
    FORM["Form Components<br/>(Formly)"]
    TABLE["Table Components<br/>listes, tri, pagination"]
end

PAGE --> FORM
PAGE --> TABLE
FORM --> PAGE
TABLE --> PAGE
```

## ASCII

```
┌────────────── UI (Signals) ──────────────┐
│                                           │
│   PageComponent                           │
│       ↕ orchestrates                      │
│   ┌────────────┐        ┌──────────────┐  │
│   │ Form        │        │  Table       │  │
│   │ Components  │        │ Components   │  │
│   └────────────┘        └──────────────┘  │
│                                           │
└───────────────────────────────────────────┘
```

---

# 2. 🔷 Couche DataSource (RxJS ViewModel)

## Mermaid

```mermaid
flowchart TD

subgraph DS["DataSource (RxJS)"]
    FILTERS["Subjects<br/>filters, search"]
    STATE["combineLatest()<br/>state réactif"]
    STREAMS["streams paginés / triés"]
end

FILTERS --> STATE --> STREAMS
```

## ASCII

```
┌───────────── DataSource (RxJS) ──────────────┐
│                                               │
│  Subjects (filters, triggers, search)         │
│               │                                │
│        combineLatest()                         │
│               │                                │
│   Flux dérivés : pagination / tri / états      │
│                                               │
└────────────────────────────────────────────────┘
```

---

# 3. 🟦 Couche BusinessService (Logique métier)

## Mermaid

```mermaid
flowchart TD

subgraph BS["BusinessService"]
    VALID["Validation métier"]
    TRANS["Transformation des modèles<br/>DTO → Domain"]
    WORKFLOW["Workflows RxJS<br/>switchMap, forkJoin"]
    API["Appels HTTP<br/>via HttpClient"]
end

VALID --> TRANS --> WORKFLOW --> API
```

## ASCII

```
┌──────────── BusinessService ────────────┐
│                                          │
│  Validation métier                       │
│        ↓                                 │
│  Transformation (DTO → Model)            │
│        ↓                                 │
│  Workflows RxJS                          │
│        ↓                                 │
│  Appels API via HttpClient               │
│                                          │
└──────────────────────────────────────────┘
```

---

# 4. 🟨 API & Core Infrastructure

## Mermaid

```mermaid
flowchart TD

subgraph CORE["Core / Infrastructure"]
    AUTH["AuthService"]
    GUARDS["Guards<br/>AuthGuard, RolesGuard"]
    INTER["Interceptors"]
    STATE["State global<br/>signalStore / RxJS"]
    HTTP["HttpClient"]
end

AUTH --> GUARDS --> INTER --> STATE --> HTTP
```

## ASCII

```
┌──────────── Core / Infrastructure ───────────┐
│                                               │
│  AuthService                                  │
│      ↓                                        │
│  Guards                                       │
│      ↓                                        │
│  Interceptors                                 │
│      ↓                                        │
│  State global                                 │
│      ↓                                        │
│  HttpClient (accès API)                       │
│                                               │
└───────────────────────────────────────────────┘
```

---

# 5. 🟫 Feature Shared (métier réutilisable transversal)

## Mermaid

```mermaid
flowchart TD

subgraph FSH["Feature Shared (métier réutilisable)"]
    FCOMP["Composants métier communs"]
    FMODEL["Modèles transversaux"]
    FPIPE["Pipes métier partagés"]
    FDIR["Directives métier"]
end
```

## ASCII

```
┌──────── Feature Shared (métier réutilisable) ───────┐
│                                                      │
│  composants métier communs                           │
│  modèles transversaux                                │
│  pipes métier                                        │
│  directives métier                                   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

# 6. 🟪 Shared (UI technique non-métier)

## Mermaid

```mermaid
flowchart TD

subgraph SHARED["Shared (UI non métier)"]
    UI["Components UI génériques"]
    DIRECTIVES["Directives UI"]
    PIPES["Pipes utilitaires"]
end
```

## ASCII

```
┌──────────── Shared (UI non métier) ──────────┐
│                                                │
│   UI Components (Button, Card, Modal, etc.)    │
│   Directives UI générales                      │
│   Pipes utilitaires (format, trim, etc.)       │
│                                                │
└────────────────────────────────────────────────┘
```

---

# 7. 🟩 Feature Domain (domaine métier)

## Mermaid

```mermaid
flowchart TD

subgraph FEATURE["Feature : Domaine métier"]
    PAGES["pages/"]
    COMPS["components/"]
    SERV["services/ (BusinessService + DataSource)"]
    MODELS["models/"]
end
```

## ASCII

```
┌────────────── Feature (domaine métier) ───────────────┐
│                                                        │
│   pages/                                               │
│   components/                                          │
│   services/ (BusinessService + DataSource)             │
│   models/                                              │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

# 📌 Fin du document
Ce fichier peut être placé dans :

```
docs/architecture-diagrams.md
```

Ou dans :

```
.cursor/architecture-diagrams.md
```

Selon ton workflow interne.
