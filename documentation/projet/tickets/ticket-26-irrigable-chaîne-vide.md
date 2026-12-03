# Ticket 26 — Irrigable : chaîne vide au lieu de null

> **Provenance** : recette de validation (observation L29, 2026-11-27)
> Statut : **❌ Non traité** · Priorité : **basse** · Type : bug (données)
> Date de création : 2026-11-27

---

## 1. La demande

> « on a un irrigable à `""` au lieu de null »

Observé pendant la recette de validation : dans les données (assolement /
contraintes de surface), le champ `irrigable` est parfois une **chaîne vide**
`""` au lieu de `null` (ou `true`/`false`).

## 2. Analyse

### 2.1 Où est le champ

À vérifier :

- le schéma frontend (`src/schemas/…` — rotation / contrainte) ;
- le sérialiseur backend (marshmallow) si le champ transite par l'API ;
- les workspaces existants (`workspace.json`) — des valeurs `""` peuvent y être
  persistées.

### 2.2 Impact

- `""` est **falsy** comme `null` → les `if (rotation.irrigable)` ne sont pas
  trompés ; mais :
  - les comparaisons strictes (`=== null`, `=== ''`) se comportent différemment ;
  - l'affichage d'un `""` dans un select/checkbox peut afficher une option
    vide au lieu de rien ;
  - la validation de formulaire (`required`) peut accepter/rejeter différemment
    `""` vs `null`.

### 2.3 Cause probable

Un champ texte laissé vide dans un formulaire qui sérialise `""` au lieu de
`null` (comportement par défaut de beaucoup de contrôles), ou un mapping CSV
qui convertit la cellule vide en `""`.

## 3. Recommandation (à affiner après analyse du code)

1. Identifier où `irrigable` est saisi/sérialisé (formulaire, schéma, mapping).
2. Normaliser : `null` (ou `false`) au lieu de `""` à la saisie **et** à la
   lecture (migration légère des workspaces existants si nécessaire).
3. Ajouter une règle de validation si le champ est obligatoire.

## 4. Critères d'acceptation

1. Un `irrigable` non renseigné est stocké `null` (pas `""`).
2. Pas d'option vide affichée dans les selects/checkboxes liés.
3. Les workspaces existants avec `""` sont normalisés à la charge (ou à la
   prochaine sauvegarde).

## 5. Estimation

~0,5 j (analyse + normalisation + éventuelle migration workspace).
