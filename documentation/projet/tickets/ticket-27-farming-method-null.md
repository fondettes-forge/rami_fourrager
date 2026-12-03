# Ticket 27 — Null dans farming method au lieu de string

> **Provenance** : recette de validation (observation L30, 2026-11-27)
> Statut : **❌ Non traité** · Priorité : **basse** · Type : bug (données)
> Date de création : 2026-11-27

---

## 1. La demande

> « null dans farming méthode au lieu de string »

Observé pendant la recette de validation : le champ `farming_method` (méthode
de conduite d'une rotation : `P` = pâture, `F` = fourrage, etc.) est parfois
`null` au lieu d'une **chaîne de caractères** attendue.

## 2. Analyse

### 2.1 Où est le champ

`farming_method` apparaît dans les données STIC (`stic_periods[].farming_method`)
et/ou dans les rotations de l'assolement (`farm.rotations[].farming_method`).
Les getters `mixins.js` testent par ex. :

```js
if (sp.farming_method === 'P' && sp.production > 0) { ... }
```

### 2.2 Impact

- `null === 'P'` est `false` → **pas de crash**, mais la période est silencieusement
  exclue des calculs de production/pâture (production = 0 pour cette période).
- Si l'UI affiche `farming_method` dans une table, `null` s'affiche comme vide
  (alors que la méthode est censée être connue depuis la baguette référentielle).
- C'est un **symptôme de données** : la valeur devrait provenir du référentiel
  (STIC) ou être saisie à la création de la rotation.

### 2.3 Cause probable

- une rotation custom créée sans `farming_method` (champ non renseigné dans le
  formulaire) ;
- ou un mapping CSV qui laisse la cellule vide → `null`.

## 3. Recommandation (à affiner après analyse du code)

1. Vérifier dans le référentiel et les workspaces où `farming_method` est `null`.
2. À la création/édition d'une rotation : champ **obligatoire** (règle `required`)
   ou valeur par défaut cohérente.
3. À la charge des données : si `farming_method` est `null`, soit le corriger
   depuis la baguette STIC source, soit le signaler (pas de valeur silencieuse).
4. Garder les `=== 'P'` des mixins tels quels (pas de fallback `|| 'F'` qui
   masquerait le problème).

## 4. Critères d'acceptation

1. Une rotation sans `farming_method` ne peut pas être enregistrée (règle
   required) — ou la valeur est héritée de la baguette source.
2. Plus de `null` dans `farming_method` dans les workspaces de démo.
3. Les calculs de production/pâture ne sont pas silencieux : une méthode manquante
   est visible (message/validaton) plutôt qu'ignorée.

## 5. Estimation

~0,5 j (analyse des données + règle de validation + éventuelle normalisation).
