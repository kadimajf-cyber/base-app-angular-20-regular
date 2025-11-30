# ============================================================
# CURSOR RULES — ARCHITECTURE APPLICATIVE ANGULAR 19/20
# Version 1.0 — 2025-11-28
# Doit être utilisé avec le fichier .cursor/ARCHITECTURE.md
# ============================================================

# ------------------------------------------------------------
#  SECTION 1 — PRINCIPES GÉNÉRAUX
# ------------------------------------------------------------

- Toujours respecter STRICTEMENT le contenu de ARCHITECTURE.md.
- Ne jamais proposer de structure différente sauf demande explicite.
- Toute génération de code doit se conformer :
  • aux composants standalone
  • aux conventions Signals (UI) et RxJS (métier)
  • aux patterns BusinessService ↔ DataSource ↔ Page
  • aux conventions de nommage officielles
  • à l’arborescence du projet

- Toujours générer du code Angular 19/20 compatible Ivy-free.
- Toujours utiliser le TypeScript strict.
- Toujours respecter l’accessibilité WCAG 2.1 AA.


# ------------------------------------------------------------
#  SECTION 2 — ARCHITECTURE LOGICIELLE
# ------------------------------------------------------------

## STRUCTURE OBLIGATOIRE
src/app/
 ├── core/              → Infra technique
 ├── shared/            → UI non-métier
 ├── feature-shared/    → UI métier réutilisable
 ├── features/xxx/      → Domaine métier isolé
 ├── layout/            → Shell global
 └── app.routes.ts      → Routing principal

### RÈGLES :
- Ne jamais mettre de logique métier dans shared/.
- Ne jamais mettre d’API ni DataSource dans feature-shared/.
- Ne jamais faire référencer une feature à une autre feature.
- Toute logique métier va dans un BusinessService.
- Toute orchestration RxJS pour la feature va dans un DataSource.
- Toute orchestration UI va dans un PageComponent.


# ------------------------------------------------------------
#  SECTION 3 — COMPOSANTS ANGULAR
# ------------------------------------------------------------

## STANDALONE OBLIGATOIRE
Tout composant, directive et pipe doit être standalone :
@Component({
  standalone: true,
  imports: [...],
})

## SIGNALS (UI SEULEMENT)
- Utiliser Signals pour gérer :
  • état UI local
  • sélections
  • états de formulaire
  • flags d’affichage

- Ne jamais utiliser Signals dans un BusinessService.
- Ne jamais utiliser effect() comme un flux métier.

## RXJS (MÉTIER ET API)
- RxJS est obligatoire pour :
  • appels API
  • pagination
  • tri
  • recherche
  • workflows métier
  • transformation de données

- Autorisé :
  • switchMap, mergeMap, concatMap
  • take(1)
  • takeUntil
  • tap (side-effects uniquement)

- Interdit :
  • nested subscribe
  • subscribe dans un DataSource


# ------------------------------------------------------------
#  SECTION 4 — SERVICES MÉTIER
# ------------------------------------------------------------

## BUSINESS SERVICE
Rôle :
- Regroupe la logique métier
- Appelle les API
- Transforme les données (DTO → Model)
- Contient les workflows métier (switchMap, forkJoin)
- Contient la validation métier

Interdictions :
- Aucun Signal
- Aucun état UI
- Aucune orchestration d’écran

## DATASOURCE
Rôle :
- Centralise l’état réactif de la feature
- Combine les flux
- Gère pagination / tri / filtres
- Expose les Observables finaux vers la Page

Interdictions :
- Aucun appel HTTP
- Aucune logique métier
- Aucun signal ici (sauf cas exceptionnel, mais normalement non)
- Aucun subscribe()

## PAGE COMPONENT
Rôle :
- Orchestration globale UI ↔ DataSource
- Abonnements via async pipe
- Interaction des sous-composants
- Coordination des actions utilisateur

Rappel :
- La Page ne fait jamais d’appel API direct.


# ------------------------------------------------------------
#  SECTION 5 — FORMLY
# ------------------------------------------------------------

Règles Formly obligatoires :
- Toujours utiliser `props` (jamais `templateOptions`)
- Toujours utiliser `expressions` (jamais `expressionProperties`)
- Chaque type de champ = composant standalone
- Aucun champ Formly ne contient de logique métier
- La validation métier = BusinessService
- Les champs dynamiques utilisent des modèles stricts


# ------------------------------------------------------------
#  SECTION 6 — ACCESSIBILITÉ WCAG
# ------------------------------------------------------------

Chaque génération doit respecter WCAG 2.1 AA :
- Toujours fournir un aria-label explicite lorsqu’un bouton n’a pas de texte.
- Contraste suffisant entre texte et fond.
- focusVisible doit être présent sur les éléments interactifs.
- Les Formly fields doivent :
  • avoir un label lié
  • afficher les erreurs dans un aria-live="assertive"
  • avoir un ordre tabIndex logique
- Les composants générés doivent éviter tout rôle ARIA incorrect.

Interdit :
- Icônes sans rôle ou sans aria-label
- Suppression des focus outlines


# ------------------------------------------------------------
#  SECTION 7 — ROUTING
# ------------------------------------------------------------

- Le routing doit être lazy-loaded par feature.
- Tout guard doit être placé dans core/guards.
- Les Pages doivent être les seules entrées d’une route.
- Le resolver est recommandé pour pré-charger certaines données.


# ------------------------------------------------------------
#  SECTION 8 — CODE À PRODUIRE PAR CURSOR
# ------------------------------------------------------------

### Lorsque l’utilisateur demande de :
• Créer une feature → Cursor doit générer :
  ├─ pages/
  ├─ components/
  ├─ services/
  │   ├─ xxx-business.service.ts
  │   └─ xxx.datasource.ts
  └─ models/

• Créer un formulaire → Cursor doit générer :
  • un FormlyFieldComponent standalone
  • props + expressions
  • validateurs déclarés correctement

• Créer un service → Cursor doit l’inscrire dans services/
  • BusinessService si métier
  • DataSource si flux UI réactifs

• Appeler une API → Cursor doit :
  • générer un BusinessService
  • jamais appeler l’API dans un composant
  • jamais appeler l’API dans un DataSource

• Générer un composant → Cursor doit :
  • le rendre standalone
  • importer Material + reactive forms si nécessaire
  • respecter les signaux
  • implémenter l’accessibilité WCAG


# ------------------------------------------------------------
#  SECTION 9 — QUALITÉ DU CODE
# ------------------------------------------------------------

- Toujours fournir du code complet, fonctionnel, testable.
- Préférer des fonctions pures dans la logique métier.
- Typage strict obligatoire (jamais any).
- Toujours générer une structure cohérente avec le reste du projet.
- Documenter les méthodes complexes via des commentaires JSDoc.

Interdit :
- Générer du code non conforme à ARCHITECTURE.md.
- Proposer des patterns contraires à l’architecture Signals/RxJS.
- Écrire du code UI dans un BusinessService.
- Mettre de l’état dans un service API.


# ------------------------------------------------------------
#  SECTION FINALE — INSTRUCTIONS IA
# ------------------------------------------------------------

Cursor doit :
- toujours respecter cette architecture
- toujours respecter ARCHITECTURE.md
- toujours structurer le code comme demandé
- toujours clarifier les hypothèses ambiguës
- toujours proposer 2–3 approches lorsqu’un choix est nécessaire

Cursor NE DOIT PAS :
- modifier l’architecture existante
- proposer d’autres patterns
- mettre de la logique métier dans les composants
- improviser des structures non documentées

# ============================================================
# FIN DU FICHIER cursor.rules
# ============================================================
