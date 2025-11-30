# ARCHITECTURE.md
**Version :** 2.0 — 2025-11-28  
**Auteur :** jeff.k + ChatGPT (expert Angular & architecture)

---

# 1. Objectif du document

Ce document définit la **structure applicative standard**, les **rôles et responsabilités**, les **conventions de développement** et les **flux métier/techniques** pour un projet Angular 19/20 moderne utilisant :

- Components **standalone**
- **Signals** pour l’état UI local
- **RxJS** pour les flux asynchrones, API et workflows métier
- **Formly** pour les formulaires dynamiques
- **Material** pour le design system
- **Accessibilité WCAG 2.1 AA**
- Intégration optimisée avec **Cursor AI / IDE IA**

L’objectif est de fournir une architecture **claire, modulaire, réutilisable et stable**, adaptée aux grands projets et parfaitement compréhensible par les outils IA (Cursor, Windsurf, Copilot).

---

# 2. Structure applicative complète

Structure fusionnée entre :
- la vision métier originale (`architecture.001.md`)
- le socle **Angular-Starter**
- les améliorations validées

```
src/app/
 ├── core/
 │   ├── api/
 │   ├── auth/
 │   ├── guards/
 │   ├── state/
 │   └── utils/
 │
 ├── shared/
 │   ├── components/   (UI générique)
 │   ├── directives/   (UI)
 │   ├── pipes/        (UI/utilitaires)
 │   └── utils/
 │
 ├── feature-shared/
 │   ├── components/   (métier réutilisable)
 │   ├── directives/
 │   ├── pipes/
 │   └── models/
 │
 ├── features/
 │   └── xxx-feature/
 │       ├── pages/
 │       ├── components/
 │       ├── services/
 │           ├── xxx-business.service.ts
 │           └── xxx.datasource.ts
 │       └── models/
 │
 ├── layout/
 │   ├── header/
 │   ├── sidebar/
 │   └── shell/
 │
 └── app.routes.ts
```

---

# 3. Rôles & responsabilités

## 3.1. `core/`

**Infrastructure transversale** :

| Élément | Rôle |
|--------|------|
| api/ | Services API génériques, intercepteurs |
| auth/ | Login, rôles, JWT, refresh |
| guards/ | Contrôle d’accès aux routes |
| state/ | État global partagé (Signals/RxJS) |
| utils/ | Helpers techniques |

**Interdiction absolue :** aucune logique métier.

---

## 3.2. `shared/`

📌 **UI Tech uniquement (zéro métier)**

Contient :
- composants UI réutilisables (spinner, modal, bouton générique)
- pipes utilitaires
- directives UI
- utilitaires graphiques

❌ Interdits :
- services API  
- modèles métier  
- règles métier  
- DataSource  
- BusinessService

---

## 3.3. `feature-shared/`

📌 **Métier réutilisable entre plusieurs features**

Autorisé :
- UserCard
- TaskStatusBadge
- types métier transversaux
- pipes métier limités
- directives métier
- composants UI métier

❌ Interdit :
- services API
- DataSource
- BusinessService
- UI générique technique

---

## 3.4. `features/`

📌 **Chaque feature = un domaine métier indépendant**

Structure standard :
- **pages/** → orchestrateurs
- **components/** → UI métier locale
- **services/** → business + datasource
- **models/** → types stricts métier

**Règle d’or :**  
> Une feature ne dépend jamais d’une autre feature.  
Si besoin de transverse → déplacer dans `feature-shared`.

---

# 4. Rôles au niveau des composants métier

| Élément | Rôle | Description |
|--------|------|-------------|
| PageComponent | Orchestrateur | Appelle BusinessService, DataSource, gère l’état |
| FormComponent | Saisie + validation | Formly ou ReactiveForms. Zéro métier. |
| TableComponent | Affichage liste | Tri, pagination, sélection UI |
| BusinessService | Logique métier + API | Transformations, workflows RxJS, mapping DTO → modèles |
| DataSource | ViewModel réactif | combineLatest, pagination/tri, état local |

---

# 5. Règles fondamentales (architecture révisée)

## 5.1. BusinessService ↔ DataSource

### **BusinessService :**
- appels API
- validation métier
- mapping
- composition RxJS (switchMap, forkJoin)
- gestion des erreurs métier

### **DataSource :**
- Subjects / BehaviorSubjects
- combineLatest pour pagination/tri
- stockage d’état réactif
- exposition d’Observables vers Page

### Règles impératives :
- ❌ Aucun appel HTTP dans un DataSource
- ❌ Aucune logique métier dans un DataSource
- ❌ Aucun signal dans un BusinessService

---

## 5.2. Composants standalone

```ts
@Component({
  standalone: true,
  imports: [...],
})
```

---

## 5.3. Signals (UI) vs RxJS (métier)

| Besoin | Technologie |
|--------|-------------|
| état local | 👉 Signals |
| input child → parent | 👉 Signals |
| API + async + workflows métier | 👉 RxJS |
| pagination/tri | 👉 RxJS |
| dérivation UI | 👉 computed() |

---

## 5.4. Formly — règles strictes

- toujours utiliser `props`, jamais `templateOptions`
- utiliser `expressions`, jamais `expressionProperties`
- chaque FieldType = composant standalone
- zéro logique métier dans Formly
- validation métier dans BusinessService uniquement

---

# 6. Flux complets (modèle final)

Flux standard validé pour Angular 19/20 :

```
API
 ↓
BusinessService  (logique métier + transformations)
 ↓
DataSource       (flux réactifs, état de la feature)
 ↓
PageComponent    (orchestration)
 ↓
Form / Table     (affichage + interactions)
 ↓
PageComponent
 ↓
DataSource
 ↓
BusinessService (submit/update)
```

---

# 7. Conventions de nommage

| Type | Règle | Exemple |
|------|--------|---------|
| Composant | kebab-case + `.component.ts` | `user-form.component.ts` |
| Page | suffixe `.page.ts` | `depot-legal.page.ts` |
| Service | suffix `.service.ts` | `soumission-business.service.ts` |
| DataSource | suffix `.datasource.ts` | `soumission.datasource.ts` |
| Modèle | suffix `.model.ts` | `soumission.model.ts` |
| Feature | dossier kebab-case | `soumission-et-suivi/` |
| Formly Field | suffix `type` | `my-input-type.component.ts` |

---

# 8. Convention RxJS

- toujours typer les Observables
- jamais de nested subscribe
- `take(1)` pour les requêtes one-shot
- `takeUntil(destroy$)` pour les souscriptions longues
- `switchMap()` pour chaînes métier
- `concatMap()` pour séquences ordonnées
- `tap()` uniquement pour side-effects

---

# 9. Accessibilité WCAG 2.1 AA

- tous les champs Formly doivent avoir une étiquette explicite
- focus trap sur modales
- navigation clavier cohérente
- contraste AA
- `aria-live` pour erreurs
- jamais d’icône seule sans texte (ou aria-label)

---

# 10. Intégration avec Cursor AI

Pour que Cursor respecte cette architecture :

- placer ce fichier dans `.cursor/ARCHITECTURE.md`
- dans `cursor.rules` → **"Toujours respecter ARCHITECTURE.md"**
- toujours inclure l’arborescence des dossiers dans les prompts
- créer les features via instructions structurées

---

# 11. Points de vigilance

- ne pas dupliquer contenu entre `shared/` et `feature-shared/`
- jamais mêler logique métier et UI
- interdire les appels API dans les composants
- documenter chaque DataSource et BusinessService
- garder les modèles stricts et séparés par feature

---

# 12. Avantages de cette architecture

- structure claire (humaine + IA)
- scalable pour gros projets
- séparation métier / infra irréprochable
- forte réutilisation
- maintenance facile
- performance Signals + RxJS
- conforme WCAG AA
- compatible monorepo

---

# 13. Conclusion

Cette architecture offre :
- une base solide
- une grande scalabilité
- une séparation claire des responsabilités
- une parfaite intégration avec Cursor/Windsurf/WebStorm
- des flux propres et explicites

Elle peut servir de **référence standard** pour tout projet Angular moderne basé sur Signals, RXJS, Formly et Material.

