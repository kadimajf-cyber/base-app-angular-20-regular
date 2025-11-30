#  Architecture Applicative Angular 19/20  
### Projet — Architecture Professionnelle avec Signals, RxJS, Formly et Cursor AI  
Version 2.0 — 2025-11-28

---

## 📌 À propos du projet

Ce projet propose une architecture complète, moderne et évolutive pour Angular 19/20.  
Il s’appuie sur :

- **Components standalone**
- **Signals** pour l’état UI local
- **RxJS** pour la logique métier
- **Formly** pour les formulaires dynamiques
- **Angular Material** pour le design système
- **Accessibilité WCAG 2.1 AA**
- **Cursor AI** comme moteur de génération assistée
- **Structure modulaire, scalable, maintenable**

L’objectif : fournir un standard robuste, clair et industrialisable pour les équipes de développement.

---

# 🏛️ Structure du projet

```
src/app/
 ├── core/              → Infrastructure (API, Auth, Guards, State)
 ├── shared/            → UI technique non-métier
 ├── feature-shared/    → UI métier réutilisable entre features
 ├── features/          → Domaines métier isolés
 │   └── xxx-feature/
 │       ├── pages/
 │       ├── components/
 │       ├── services/
 │       │   ├── xxx-business.service.ts
 │       │   └── xxx.datasource.ts
 │       └── models/
 ├── layout/            → Shell global (header, sidebar)
 └── app.routes.ts      → Routing principal
```

---

# 🎯 Principes d’architecture

Cette architecture applique **la séparation stricte des responsabilités**.

### ✔ BusinessService  
- Logique métier  
- Appels API  
- Workflows RxJS (`switchMap`, `forkJoin`, etc.)  
- Mapping DTO → modèles métiers  

### ✔ DataSource  
- ViewModel réactif  
- combineLatest()  
- pagination / tri / filtres  
- état de la feature (RxJS uniquement)  

> ⚠️ **Aucun appel API dans un DataSource.**  
> ⚠️ **Aucun signal dans un BusinessService.**

### ✔ PageComponent  
- Orchestrateur de la feature  
- Connexions DataSource ↔ UI  
- Gestion d’événements  

### ✔ Composants UI  
- État UI local (Signals)  
- Jamais de logique métier  
- Jamais d’appels API  

---

# 💡 Technologies clés

| Technologie | Rôle |
|------------|------|
| **Signals** | État local UI, computed() |
| **RxJS** | Logique métier, API, workflows |
| **Standalone Components** | Architecture modulaire |
| **Formly** | Formulaire dynamique |
| **Material** | UI cohérente et accessible |
| **WCAG 2.1 AA** | Accessibilité obligatoire |

---

# 🧩 Conventions Formly

✔ Toujours utiliser :

```ts
props: { ... }
expressions: { ... }
```

❌ Ne jamais utiliser :  
`templateOptions`, `expressionProperties`.

✔ Chaque FieldType = composant standalone.  
✔ Aucune logique métier dans Formly.

---

# 🌐 Accessibilité (WCAG 2.1 AA)

Le projet doit respecter les normes :

- Labels explicites
- aria-live pour erreurs
- aria-expanded / aria-controls
- Focus visible et cohérent
- Contraste minimal AA
- Navigation clavier logique

---

# ⚙️ Conventions de nommage

| Type | Exemple |
|------|---------|
| Page | `soumission.page.ts` |
| Composant | `soumission-form.component.ts` |
| BusinessService | `soumission-business.service.ts` |
| DataSource | `soumission.datasource.ts` |
| Model | `soumission.model.ts` |
| Feature | `soumission/` |

---

# 🔄 Flux complet d'une feature

```
API
→ BusinessService (logique métier)
→ DataSource (flux réactifs)
→ PageComponent (orchestration)
→ Components (UI)
→ PageComponent (événements)
→ DataSource
→ BusinessService (submit/update)
```

---

# 🤖 Intégration avec Cursor AI

Cursor est utilisé comme assistant IA pour :

- générer des features complètes
- créer services, DataSource, modèles, components
- respecter automatiquement l’architecture

Le fichier `.cursor/cursor.rules` impose :

- architecture stricte  
- interdictions (no API in DataSource, no signals in BusinessService)  
- conventions Signals/RxJS  
- conventions Formly  
- accessibilité WCAG  
- patterns de génération  

Cursor **ne doit jamais** :
- créer un composant non-standalone  
- mettre de la logique métier dans un composant  
- créer une feature sans pages/ | components/ | services/ | models/  
- appeler une API directement dans un PageComponent  

---

# 🧪 Qualité du code

- TypeScript strict  
- Aucun `any`  
- Aucun nested subscribe  
- Code commenté via JSDoc  
- Services testables  
- Components découplés

---

#  Installation & lancement

```bash
npm install
npm start
```

Angular démarre sur `http://localhost:4200`.

---

# 📂 Scripts disponibles

| Commande | Rôle |
|----------|------|
| `npm start` | Démarre l’application |
| `npm run build` | Build production |
| `npm test` | Tests unitaires |
| `npm run lint` | Linter TS |
| `npm run format` | Formatage du code |

---

# 📝 Documents associés

- `.cursor/cursor.rules`  
- `.cursor/ARCHITECTURE.md`  
- `README.md`  
- Diagrammes (optionnels)

---

# 👍 Contribution

Toutes contributions doivent respecter :

- l’architecture
- les conventions Signals/RxJS
- les règles Cursor
- les normes WCAG

---

# 🧑‍💻 Auteur

**jeff.k** — Développeur Front-End Angular  
+ ChatGPT (expert Angular, RxJS, IA devtools)
