# Ticket 29 — Assolement : retrait des surfaces à contraintes (ex-ticket 11 §2.2)

> **Provenance** : todo.md (2026-11-27) — « dans assolement on enlève les
> surfaces à contraintes, enlever les contraintes lors de la saisie des surfaces »
> + ticket 11 §2.2 (bonus, validé par cette demande)
> Statut : **❌ Non traité** · Priorité : **moyenne** · Type : correction
> Date de création : 2026-11-27
> Dépend : ticket 11 (2.1 compteur — fait)

---

## 1. La demande

> « dans assolement on enlève les surfaces à contraintes, enlever les
> contraintes lors de la saisie des surfaces »

C'est le **§2.2 du ticket 11** (bonus « retrait des Surfaces à Contraintes »),
initialement « à valider avec Antoine ». La demande du todo **valide** ce
retrait : il faut enlever les contraintes lors de la saisie des surfaces.

## 2. Analyse (rappel du ticket 11 §2.2)

### 2.1 Ce qui existe

- `farm.js` : getter `totalConstrainedSurfaces`, `validateSurface` ;
- `Farm.vue` : colonne `constraint.name` dans la table des rotations (L203, L252),
  bloc « Surfaces à Contraintes » (irrigable / labourable / superficiel /
  atteignable) ;
- `fr.json` : clés `farm.dimensioning.constrained_*` ;
- workspaces existants : `constrainedSurfaces` + `rotation.constraint` dans le
  JSON (pas de migration prévue — simplement non affichés/non vérifiés).

### 2.2 Ce qu'il faut retirer

1. Le bloc « Surfaces à Contraintes » du formulaire de dimensionnement.
2. La colonne `constraint.name` de la table des rotations.
3. La validation `validateSurface` (contraintes) — garder `validateRotation`
   (surface > 0, somme ≤ SAU).
4. Les getters `totalConstrainedSurfaces` et la logique associée.
5. Les clés i18n `farm.dimensioning.constrained_*`.

### 2.3 Ce qu'on ne fait pas

- **Pas de migration** des workspaces existants : les `constrainedSurfaces` et
  `rotation.constraint` restent dans le JSON (invisibles, non vérifiées) —
  cohérent avec l'architecture (pas d'écriture destructive sur les données
  utilisateur).
- Le **compteur de surface (2.1)** est inchangé.

## 3. Recommandation

1. `Farm.vue` : retirer le bloc contraintes + la colonne `constraint.name`.
2. `farm.js` : retirer `totalConstrainedSurfaces` / `validateSurface` (ou les
   laisser sans les appeler — à trancher selon la propreté voulue).
3. `fr.json` : retirer les clés `constrained_*`.
4. Tests : mettre à jour `farm.spec.js` si il référence les contraintes.

## 4. Critères d'acceptation

1. Plus de bloc « Surfaces à Contraintes » dans le formulaire Assolement.
2. Plus de colonne « Contrainte » dans la table des rotations.
3. La saisie d'une rotation ne vérifie que : surface > 0 et somme ≤ SAU.
4. Les workspaces existants chargent sans erreur (les contraintes sont ignorées).
5. Pas de régression sur le compteur de surface (2.1, ticket 11).

## 5. Estimation

~0,5 j (retrait UI + store + i18n + tests).
