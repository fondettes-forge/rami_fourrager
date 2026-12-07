# Index des tickets — Rami

> Liste de référence : [Rami-liste-tickets.md](Rami-liste-tickets.md) (mail oct. 2026)
>
> - [mapping-devis-tickets.md](mapping-devis-tickets.md) (devis 2025) — vue
>   **par ticket** (couverture des items du .ods).
> - [devis_en_attente/INDEX.md](../devis_en_attente/INDEX.md) — vue
>   **par devis** (chaque devis 01D–05D avec ses tâches, son total, son statut
>   de facturation, et les tickets associés).
> - Chaque ticket a une doc d'analyse/préco dédiée (`ticket-N-slug.md`).
>   Travaux non traités : [BACKLOG.md](BACKLOG.md).
>   Chaque ticket indique sa **provenance** (mail oct. 2026 / devis 2025 / TODO code).
>   Mise à jour : 2026-11-27 (fix `soldedStock.RT` ticket 12 §8 ; **recette de validation** :
>   4 tickets archivés dans [fait/](fait/), 9 tickets revus — commentaire ajouté au ticket ;
>   **todo.md vidé → tickets 26-29**).

## Légende statut

| Statut                        | Sens                                                                      |
| ----------------------------- | ------------------------------------------------------------------------- |
| ✅ **Fait** (archivé `fait/`) | code + tests + **recette de validation OK** (archivé dans [fait/](fait/)) |
| 🔧 **À reprendre**            | implémenté mais **recette KO** (commentaire de validation dans le ticket) |
| ✅ **Implémenté**             | code corrigé + tests, non commit (validé en local)                        |
| 📄 **Doc écrite**             | analyse/préco faite, à implémenter                                        |
| 📄 **Doc écrite (doublon)**   | doublon d'un autre ticket, corrigé via celui-ci                           |
| ⏳ **À clarifier**            | en attente de décision (INRAE/équipe)                                     |
| ❌ **Non traité**             | ni doc, ni code                                                           |

## Tableau de bord

| #   | Ticket                                                      | Type         | Priorité  | Statut                           | Doc                                                        | Provenance                 | Dépendances / notes                                                                                                                                                             |
| --- | ----------------------------------------------------------- | ------------ | --------- | -------------------------------- | ---------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Carte ration introuvable (Troupeau/Grange)                  | Bug          | Haute     | ✅ **Fait**                      | [ticket-1](fait/ticket-1-carte-ration-introuvable.md)      | Mail oct. 2026             | **recette KO (2026-11-27) → implémenté + validé (2026-11-27)** : (a) bloc « copier » (référentiel + custom) + (b) codes en bout de ligne — §7 ; **archivé dans [fait/](fait/)** |
| 2   | Paille non comptabilisée (STOCKS/COUTS)                     | Bug          | Haute     | 🔧 **À reprendre**               | [ticket-2](ticket-2-paille-stocks-couts.md)                | Mail oct. 2026             | **= ticket 8** ; **recette KO en cours (2026-11-27)** : 2 flux paille aliment/logement, création comme les autres stocks, bug conso STOCKS/COUTS (a–d)                          |
| 3   | Paille (et céréales) en tonnes                              | Correction   | Moyenne   | 🔧 **À reprendre** (2.1 partiel) | [ticket-3](ticket-3-paille-cereales-tonnes.md)             | Mail oct. 2026             | paille ✅ ; **recette KO (2026-11-27)** : bug STOCKS/COUTS avec de la paille (même famille que ticket 2) ; 2.2 céréales → [backlog BL-1](BACKLOG.md)                            |
| 4   | Bouton « AJOUTER » Présence inutile                         | Correction   | Basse     | ✅ Implémenté                    | [ticket-4](ticket-4-bouton-ajouter-presence.md)            | Mail oct. 2026             | — (prop `showAddButton` sur PeriodLayout)                                                                                                                                       |
| 5   | Dupliquer / adapter une carte ration                        | Nouveauté    | Moyenne   | 🔧 **À reprendre**               | [ticket-5](ticket-5-dupliquer-carte-ration.md)             | Mail oct. 2026             | **recette KO à améliorer (2026-11-27)** : appliquer le pattern de duplication des valeurs des baguettes/profils (choisir la source dans le formulaire)                          |
| 6   | Cartes rations introuvables dans Troupeau                   | Bug          | Haute     | ✅ **Fait** (doublon du 1)       | [ticket-6](fait/ticket-6-carte-ration-troupeau.md)         | Mail oct. 2026             | **= ticket 1** (doublon, corrigé via le 1) — archivé dans [fait/](fait/) avec le ticket 1                                                                                       |
| 7   | Décliner une baguette entre années climatiques              | Nouveauté    | Moyenne   | ✅ **Fait** (à archiver)         | [ticket-7](ticket-7-baguette-annees-climatiques.md)        | Mail oct. 2026             | **rework UI validé 2026-11-27** (bloc source + bloc « Site et années cible », §8) — option 2.3 (bouton « Dupliquer vers… ») non faite                                           |
| 8   | Aucune paille consommée (logement + alimentation)           | Bug          | Haute     | 🔧 **À reprendre**               | [ticket-8](ticket-8-paille-aucune-conso.md)                | Mail oct. 2026             | **= ticket 2** (même bloc) ; **recette KO en cours (2026-11-27)** : voir ticket 2 (a–d) ; 100 % frontend                                                                        |
| 9   | Réordonner les onglets du Bilan                             | Correction   | Basse     | ✅ **Fait**                      | [ticket-9](fait/ticket-9-ordre-onglets-bilan.md)           | Mail oct. 2026             | **recette OK (2026-11-27)** — archivé dans [fait/](fait/)                                                                                                                       |
| 10  | Périodes vides (division par zéro ?)                        | Bug          | Moyenne   | ✅ **Fait**                      | [ticket-10](ticket-10-periodes-vides.md)                   | Mail oct. 2026             | **recette OK (2026-11-27)** ; V3 + V2 + V1 (tooltip) implémentés — archiver dans [fait/](fait/)                                                                                 |
|     |                                                             |              |           |                                  |                                                            |                            |                                                                                                                                                                                 |
| 11  | Compteur de surface Assolement (+ retrait contraintes)      | Nouveauté    | Moyenne   | ✅ **Fait**                      | [ticket-11](fait/ticket-11-compteur-surface-assolement.md) | Mail oct. 2026             | **recette OK (2026-11-27)** — archivé dans [fait/](fait/) ; 2.2 retrait contraintes = bonus non fait (à valider avec Antoine)                                                   |
| 12  | Tourteaux absents de Stocks et Coûts                        | Nouveauté    | **Haute** | ✅ Implémenté (RT)               | [ticket-12](ticket-12-tourteaux-stocks-couts.md)           | Mail oct. 2026             | **Option 2 (RT) implémentée** ; re-seed CSV à faire ; annexe T4 (RC-RP) séparé ; **fix crash `soldedStock.RT` workspace ancien (§8, 2026-11-27)**                               |
| 13  | Réorganiser la liste de la Grange                           | Correction   | Basse     | 🔧 **À reprendre**               | [ticket-13](ticket-13-reorganiser-grange.md)               | Mail oct. 2026             | **recette KO (2026-11-27)** : majuscule « Autres stocks » + envisager de l'enlever ; STRAW en fin (ticket 8) ; RT après RP (ticket 12)                                          |
| 14  | Valeurs pâtures VL/VA                                       | À clarifier  | Moyenne   | ⏳ **À clarifier**               | [ticket-14](ticket-14-valeurs-patuares-vl-va.md)           | Mail oct. 2026             | **décision INRAE requise** avant code                                                                                                                                           |
| 15  | AnimalProfileModal : batch_type + rafraîchissement profils  | Bug          | Moyenne   | ✅ Implémenté                    | [ticket-15](ticket-15-animal-profile-batch-type.md)        | TODO code                  | batch_type à blanc + refresh profils (groupé avec 17)                                                                                                                           |
| 16  | Export : nom obligatoire + colonnes manquantes              | Bug          | Moyenne   | ✅ Implémenté                    | [ticket-16](ticket-16-export-nom-colonnes.md)              | TODO code                  | A (nom obligatoire) + B (message si simulation vide)                                                                                                                            |
| 17  | Validation formulaires : champs facultatifs/obligatoires    | Correction   | Moyenne   | ✅ **Fait**                      | [ticket-17](fait/ticket-17-validation-formulaires.md)      | Devis 2025 (R10)           | **recette OK (2026-11-27)** — archivé dans [fait/](fait/) ; profils animaux ✅ (groupé avec 15) ; baguettes à faire (groupe B ticket 7)                                         |
| 18  | Tooltip « nb génisses à garder »                            | Correction   | Basse     | ✅ **Fait**                      | [ticket-18](fait/ticket-18-tooltip-genisses.md)            | Devis 2025 (R11)           | **recette OK (2026-11-27)** — archivé dans [fait/](fait/) ; v-tooltip sur le champ « Nombre d'animaux » (HerdModal + BatchDetails)                                              |
| 19  | Graphique « pâture verte disponible et besoin du troupeau » | Nouveauté    | Moyenne   | ✅ **Fait**                      | [ticket-19](fait/ticket-19-graph-pature-verte.md)          | Devis 2025 (R12)           | **recette OK (2026-11-27)** — archivé dans [fait/](fait/) ; graphique barres 2 séries sous le RotationGraph                                                                     |
| 20  | Formulaire gestion sites (création/màj/supp + années)       | Nouveauté    | **Haute** | 🔧 **À reprendre**               | [ticket-20](ticket-20-gestion-sites.md)                    | Devis 2025 (R27)           | **recette KO (2026-11-27, détail à préciser)** ; Option A (workspace local) — implémenté 2026-11-25                                                                             |
| 21  | Duplication de simulation (« Enregistrer-sous »)            | Nouveauté    | Moyenne   | 🔧 **À reprendre**               | [ticket-21](ticket-21-duplication-simulation.md)           | Devis 2025 (R29)           | **recette KO (2026-11-27)** : le modal de duplication ne se referme pas (même sur Annuler) ; copie profonde + modal nom — implémenté 2026-11-25                                 |
| 22  | Colonne « source » pour les baguettes                       | Nouveauté    | Basse     | ✅ **Fait**                      | [ticket-22](fait/ticket-22-source-baguettes.md)            | Devis 2025 (R33)           | **recette OK (2026-11-27)** — archivé dans [fait/](fait/) ; migration `d3f8a21c9b4e` + re-seed                                                                                  |
| 23  | Feedback login (erreur / user inexistant)                   | Bug          | Moyenne   | ✅ Implémenté                    | [ticket-23](ticket-23-feedback-login.md)                   | Devis 2025 (R38)           | `v-alert` + state.error + i18n                                                                                                                                                  |
| 24  | Métadonnées référentiel (résumé baguette + doc injecteur)   | Nouveauté    | **Haute** | 🔧 **À reprendre**               | [ticket-24](ticket-24-metadata-referentiel.md)             | Devis 2025 (R40, ligne 39) | **recette KO (2026-11-27)** : tooltips seulement dans le workspace, pas ailleurs (selects Site/Année, tables Troupeau) ; suppression → [BL-2](BACKLOG.md)                       |
| 25  | Page des partenaires : mode pop-up logos                    | Correction   | Moyenne   | ⏳ **Au backlog**                | [ticket-25](ticket-25-page-partenaires.md)                 | Devis 2025 (R31, ligne 30) | **Partiellement traité** (`PartnersPage.vue` existe, 12 logos) — mode pop-up à améliorer **si demandé** ; [BL-3](BACKLOG.md) (2026-11-25)                                       |
| 26  | Irrigable : chaîne vide au lieu de null                     | Bug          | Basse     | ❌ **Non traité**                | [ticket-26](ticket-26-irrigable-chaîne-vide.md)            | Recette 2026-11-27 (L29)   | `irrigable` à `""` au lieu de `null` — normaliser à la saisie + migration workspace                                                                                             |
| 27  | Null dans farming method au lieu de string                  | Bug          | Basse     | ❌ **Non traité**                | [ticket-27](ticket-27-farming-method-null.md)              | Recette 2026-11-27 (L30)   | `farming_method` `null` → silencieux dans les calculs — champ obligatoire / hérité de la baguette                                                                               |
| 28  | Commandes make d'update : un seul fichier par son nom       | Amélioration | Basse     | ❌ **Non traité**                | [ticket-28](ticket-28-make-update-fichier.md)              | Recette 2026-11-27 (L32)   | re-seed ciblé (pas `mapping_all.json` en entier) — à vérifier `manage.py seed`                                                                                                  |
| 29  | Assolement : retrait des surfaces à contraintes             | Correction   | Moyenne   | ❌ **Non traité**                | [ticket-29](ticket-29-retrait-contraintes-assolement.md)   | todo.md (2026-11-27)       | = **ticket 11 §2.2** (bonus, validé) — retrait UI/store/i18n, pas de migration workspace                                                                                        |

## Synthèse

- **Total** : 29 tickets (16 du mail oct. 2026 + 9 du devis 2025 + 4 de la recette/todo 2026-11-27).
- **✅ Fait (recette OK, archivés dans [fait/](fait/))** : 8 (tickets **1** [copie carte +
  codes select — validé 2026-11-27, §7], **9**, **11**, **17** [validation profils],
  **18** [tooltip génisses], **19**, **22**
  - **à archiver** : **7** [rework UI déclinaison baguette — validé 2026-11-27, §8],
    **10** [périodes vides, V1+V2+V3]).
- **🔧 À reprendre (recette KO, commentaire de validation ajouté au ticket)** : 9
  (tickets **2+8** [bloc paille — KO en cours],
  **3** [bug paille STOCKS/COUTS], **5** [pattern duplication valeurs],
  **13** [« Autres stocks »], **20** [détail KO à préciser],
  **21** [modal ne se referme pas], **24** [tooltips workspace-only]).
- **✅ Implémenté (non validé en recette)** : 6 (tickets **4**, **12** [tourteaux RT + fix §8],
  **15**, **16**, **23** — + **14** ⏳ à clarifier INRAE) — le ticket 6 est le doublon du 1.
- **❌ Non traité (nouveaux, recette/todo 2026-11-27)** : 4 (tickets **26** [irrigable `""`],
  **27** [farming_method null], **28** [make update 1 fichier], **29** [retrait contraintes assolement
  = ticket 11 §2.2 validé]).
- **Doc écrite, prête à implémenter** : 1/25 (ticket 25).
- **Au backlog** : ticket 25 (BL-3) + BL-2 + BL-1 (céréales en tonnes, ticket 3 §2.2).

## Blocs de travail suggérés

1. **Bloc paille (tickets 2 + 8)** ✅ **fait** (commité) — 100 % frontend, `Rdt_paille`
   déjà dans `Stic.rendement`.
2. **Bloc simple/rapide** :
   (tickets 4 ✅, 9 ✅, 11 ✅ [2.1 compteur], 13 ✅ faits)
3. **Ticket 12 (tourteaux)** — **Option 2 (RT) implémentée** (2026-11-24) : nouveau
   code de stock `RT` (tourteaux), traçabilité dédiée, 4 points de contact store +
   UI Grange + CSV. **Re-seed du CSV** à faire en base. Annexe T4 (`RC-RP`) à
   traiter séparément.
4. **Tickets UX** : ticket 5 (dupliquer carte ✅), ticket 7 (décliner
   baguette ✅ B1+B3, option 2.3 à clarifier), ticket 10 (périodes vides, ~1,5 j).
5. **Ticket 14** — en attente de réponse INRAE (aucun code avant décision).

6. **Tickets TODO code** : ticket 15 (AnimalProfileModal, ~0,75 j), ticket 16
   (Export, ~1,5 j).

7. **Tickets devis 2025 restants** : 17 (~0,5 j), 18 (~0,1 j), 19 (~1 j) ✅,
   20 (~2 j) ✅, 21 (~1 j) ✅, 23 (~0,5 j), 24 (~2 j) ✅, 25 (~0,5 j) — 22 ✅, 19 ✅, 21 ✅, 20 ✅ faits.

8. **Backlog** : [BACKLOG.md](BACKLOG.md) — BL-1 (céréales en tonnes, ticket 3 §2.2,
   ~1 j), BL-2 (suppression référentiel, ex-ticket 24 §2.2, ~1 j),
   BL-3 (ticket 25, pop-up partenaires, ~0,5 j).

## Dépendances clés

- **Ticket 6 = ticket 1** (doublon, corrigé).
- **Tickets 2 = 8** (même bloc paille, traiter ensemble).
- **Ticket 12** → impacte l'ordre du **ticket 13** (si `RT`).
- **Ticket 8** (ajout `STRAW`) → impacte l'ordre du **ticket 13**.
- **Ticket 1** (prérequis) → tickets 5, 8 (paille distribuable).
- **Ticket 14** ↔ **ticket 10** (valeurs pâture).
- **Ticket 7** couvre le TODO `SticModal.vue` (copie baguette entre années climatiques).

## Conventions d'implémentation (rappel)

- **Architecture verrouillée** : app quasi stateless côté serveur ; le workspace
  local + `workspace.json` sont fondamentaux. **Pas de backend/endpoint pour les
  cartes custom** (elles vivent dans `workspace.classicFeeds`).
- **Ids custom volatils** : dérivés à la volée par `mergeLists` ; référence par
  objet (deepEqual) ou `correspondingStock`, **jamais par id**.
- **Pas de commit** sans accord explicite de l'utilisateur.
- **Tests** : specs dans `tests/unit/vuex/*.spec.js`, fixture
  `tests/unit/vuex/fixtures/rootState.json`.
