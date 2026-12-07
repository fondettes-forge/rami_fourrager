# Tableau de bord — Devis & Tickets (Rami)

> Vue d'avancement simple : **devis** (§1) + **tickets** (§2, avec le numéro de
> devis correspondant). Les détail sont dans les docs sources :
>
> - [devis_en_attente/INDEX.md](devis_en_attente/INDEX.md) — vue par devis (obsolète pour les statuts, encore utile pour le détail des tâches)
> - [projet/tickets/INDEX.md](../projet/tickets/INDEX.md) — vue par ticket
>
> **Dossiers** :
>
> - `devis_en_attente/` → devis validés, **en attente de facturation**
> - `facture/` → **devis + facture + bon de commande** = à facturer
> - `facture/envoie/` → factures déjà envoyées
>
> Taux : 50 €/h. 1 jour ≈ 8 h.

## 1. Avancement des devis

| Réf.             | Intitulé                           | Tickets              | Total (€) | Dossier             | Statut                        |
| ---------------- | ---------------------------------- | -------------------- | --------- | ------------------- | ----------------------------- |
| #2025081804D     | Duplication de simulation          | 21                   | 400       | (2025)              | ✅ facturé (ancien)            |
| #2026111901D     | Améliorations                      | 17, 18, 19           | 400       | `facture/`          | 📤 **facture envoyée**        |
| #2026111902D     | Gestion des sites                  | 20                   | 800       | `facture/`          | 📤 **facture envoyée**        |
| #2026111903D     | Correctifs (01D)                   | — (hors devis)       | 450       | `facture/`          | 📤 **facture envoyée**        |
| #2026111905D     | Divers (hors devis numéroté)       | 22, 23, 24           | 800       | `facture/`          | 📤 **facture envoyée**        |
| **#2026120701D** | Bloc paille (stocks & coûts)       | 2, 8 / 3, 13         | 1 050     | `devis_en_attente/` | ⏳ en attente BC + facture     |
| **#2026120702D** | Cartes rations (troupeau & grange) | 1, 6 / 5             | 550       | `devis_en_attente/` | ⏳ en attente BC + facture     |
| **#2026120703D** | Baguettes (années & tourteaux)     | 7 / 12               | 500       | `devis_en_attente/` | ⏳ en attente BC + facture     |
| **#2026120704D** | Divers (UX & UI, mail oct. 2026)   | 4, 9, 10, 11, 15, 16 | 600       | `devis_en_attente/` | ⏳ en attente BC + facture     |
| **#2026120705D** | Divers (recette & todo 2026-11-27) | 26, 27, 28, 29       | 400       | `devis_en_attente/` | ⏳ en attente BC + facture     |
| #2025081801D     | Correctifs (2025, origine)         | —                    | 450       | (2025)              | ✅ couvert par #2026111903D    |
| #2025081802D     | Améliorations (2025, origine)      | 17, 18, 19           | 400       | (2025)              | ✅ couvert par #2026111901D    |
| #2025081803D     | Gestion des sites (2025, origine)  | 20                   | 800       | (2025)              | ✅ couvert par #2026111902D    |
| #2025081805D     | Page Partenaires (2025, origine)   | 25                   | 400       | (2025)              | ⏸️ exécution suspendue (BL-3) |

> **Total en attente de facturation** : 3 100 € (#2026120701D → #05D).
> **Total facture envoyée** : 2 450 € (#01D, #02D, #03D, #05D de 2026).

## 2. Avancement des tickets

| #   | Ticket                                         | Type         | Statut            | Devis                   | Notes                                                     |
| --- | ---------------------------------------------- | ------------ | ----------------- | ----------------------- | --------------------------------------------------------- |
| 1   | Carte ration introuvable (Troupeau/Grange)     | Bug          | ✅ Fait (archivé)  | **02D** (1207)          | implémenté + validé 2026-11-27 (§7)                       |
| 2   | Paille non comptabilisée (STOCKS/COUTS)        | Bug          | 🔧 À reprendre    | **01D** (1207)          | = 8 ; recette KO                                          |
| 3   | Paille (et céréales) en tonnes                 | Correction   | 🔧 Partiel (2.1)  | **01D** (1207)          | 2.2 → BL-1                                                |
| 4   | Bouton « AJOUTER » Présence inutile            | Correction   | ✅ Implémenté      | **04D** (1207)          | —                                                         |
| 5   | Dupliquer / adapter une carte ration           | Nouveauté    | 🔧 À reprendre    | **02D** (1207)          | pattern duplication valeurs                               |
| 6   | Cartes rations introuvables (doublon du 1)     | Bug          | 📄 = 1            | **02D** (1207)          | fusionner                                                 |
| 7   | Décliner une baguette entre années climatiques | Nouveauté    | ✅ Fait (archivé)  | **03D** (1207)          | rework UI validé 2026-11-27 (bloc source + bloc cible)    |
| 8   | Aucune paille consommée                        | Bug          | 🔧 À reprendre    | **01D** (1207)          | = 2                                                       |
| 9   | Réordonner les onglets du Bilan                | Correction   | ✅ Fait (archivé)  | **04D** (1207)          | —                                                         |
| 10  | Périodes vides (division par zéro ?)           | Bug          | ✅ Fait (archiver) | **04D** (1207)          | V1+V2+V3                                                  |
| 11  | Compteur de surface Assolement                 | Nouveauté    | ✅ Fait (archivé)  | **04D** (1207)          | §2.2 → ticket 29                                          |
| 12  | Tourteaux absents de Stocks et Coûts           | Nouveauté    | ✅ Implémenté (RT) | **03D** (1207)          | re-seed CSV à faire                                       |
| 13  | Réorganiser la liste de la Grange              | Correction   | 🔧 À reprendre    | **01D** (1207)          | RT après RP ; « Autres stocks »                           |
| 14  | Valeurs pâtures VL/VA                          | À clarifier  | ⏳ INRAE           | **non devisé**          | décision requise                                          |
| 15  | AnimalProfileModal : batch_type + profils      | Bug          | ✅ Implémenté      | **04D** (1207)          | —                                                         |
| 16  | Export : nom obligatoire + colonnes            | Bug          | ✅ Implémenté      | **04D** (1207)          | —                                                         |
| 17  | Validation formulaires                         | Correction   | ✅ Fait (archivé)  | **01D**                 | validé 2026-11-27 ; baguettes à faire (groupe B ticket 7) |
| 18  | Tooltip « nb génisses à garder »               | Correction   | ✅ Fait (archivé)  | **01D**                 | validé 2026-11-27                                         |
| 19  | Graphique « pâture verte »                     | Nouveauté    | ✅ Fait (archivé)  | **01D**                 | —                                                         |
| 20  | Formulaire gestion sites                       | Nouveauté    | 🔧 À reprendre    | **02D**                 | détail KO à préciser                                      |
| 21  | Duplication de simulation                      | Nouveauté    | ✅ Fait (archivé)  | **04D** (2025, facturé) | fix §7 validé 2026-11-27 (payload `cancel-modal`)         |
| 22  | Colonne « source » baguettes                   | Nouveauté    | ✅ Fait (archivé)  | **05D**                 | migration `d3f8a21c9b4e`                                  |
| 23  | Feedback login                                 | Bug          | ✅ Implémenté      | **05D**                 | —                                                         |
| 24  | Métadonnées référentiel                        | Nouveauté    | 🔧 À reprendre    | **05D**                 | tooltips workspace-only                                   |
| 25  | Page des partenaires : pop-up                  | Correction   | ⏳ Backlog (BL-3)  | **04D/05D** (suspendu)  | partiellement traité                                      |
| 26  | Irrigable : chaîne vide au lieu de null        | Bug          | ❌ Non traité      | **05D** (1207)          | —                                                         |
| 27  | Null dans farming method                       | Bug          | ❌ Non traité      | **05D** (1207)          | —                                                         |
| 28  | Commandes make d'update (1 fichier)            | Amélioration | ❌ Non traité      | **05D** (1207)          | —                                                         |
| 29  | Assolement : retrait contraintes               | Correction   | ❌ Non traité      | **05D** (1207)          | = 11 §2.2                                                 |

> **Légende statut** : ✅ Fait (recette OK) · ✅ Implémenté · 🔧 À reprendre (recette KO) · 📄 Doc écrite · ⏳ À clarifier / backlog · ❌ Non traité.
>
> **Synthèse** : 29 tickets — **10 faits** (1, 6, 7, 9, 11, 17, 18, 19, 21, 22 + 10 [à archiver]) · **8 à reprendre** (2, 3, 5, 8, 13, 20, 24) · **6 implémentés** (4, 12, 15, 16, 23) · **1 non devisé** (14) · **4 non traités** (26–29) · **1 backlog** (25).

## 3. Historique des mises à jour

| Date       | Changement                                                                                                                                                                                |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-11-27 | Création du tableau de bord. Reprise des statuts depuis `projet/tickets/INDEX.md` (recette de validation) + `devis_en_attente/INDEX.md`.                                                  |
| 2026-11-27 | Réorganisation dossiers : `facture/` (devis+facture+BC à facturer) + `devis_en_attente/` (nouveaux devis) ; `facture/envoie/` = factures envoyées.                                        |
| 2026-11-27 | Création devis **#2026111910D** (400 €) pour les tickets 26–29 (recette & todo 2026-11-27).                                                                                               |
| 2026-11-27 | Factures **envoyées** : #2026111901D, #02D, #03D, #05D (dossier `facture/envoie/`).                                                                                                       |
| 2026-11-27 | **Ticket 1 validé** (recette OK) → archivé dans `projet/tickets/fait/` ; synthèse : 6 faits.                                                                                              |
| 2026-11-27 | **Tickets 17 + 18 validés** (recette OK) → archivés dans `projet/tickets/fait/` ; synthèse : 8 faits.                                                                                     |
| 2026-11-27 | **Ticket 7 validé** (recette OK, rework UI bloc source + bloc cible) → archivé dans `projet/tickets/fait/` ; synthèse : 9 faits.                                                          |
| 2026-11-27 | **Ticket 21 validé** (fix §7 — payload `cancel-modal`) → archivé dans `projet/tickets/fait/` ; synthèse : 10 faits.                                                                       |
| 2026-12-07 | **Redatement des 5 devis en attente** : #2026111906D→**#2026120701D**, #07D→**#02D**, #08D→**#03D**, #09D→**#04D**, #10D→**#05D** (date d'émission = 7 décembre 2026, fichiers renommés). |
