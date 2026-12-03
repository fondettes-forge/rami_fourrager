# Ticket 28 — Commandes make d'update : updater un seul fichier par son nom

> **Provenance** : recette de validation (observation L32, 2026-11-27)
> Statut : **❌ Non traité** · Priorité : **basse** · Type : amélioration (outillage)
> Date de création : 2026-11-27

---

## 1. La demande

> « il faut améliorer les commandes make d'update pour pouvoir update un seul
> fichier avec son nom et non mapping-all »

## 2. Analyse

### 2.1 État actuel (`Makefile`)

Les cibles d'update re-seedent **toute une catégorie** :

```makefile
update-referential:
	$(DC) exec backend python manage.py seed mapping_all.json
update-animal-profil:
	$(DC) exec backend python manage.py seed mapping_animal_profil.json
update-baguettes-fourrage:
	$(DC) exec backend python manage.py seed mapping_baguettes_fourrage.json
```

`mapping_all.json` contient **tous** les référentiels (baguettes, profils,
types de ration, …) — pour mettre à jour un seul CSV (ex.
`fichier_aliments_concentres.csv`), il faut re-seeder tout `mapping_all.json`.

### 2.2 Limites

- **Temps** : re-seed complet inutile quand un seul fichier a changé.
- **Risque** : un `mapping_all.json` qui référence un CSV modifié à moitié peut
  re-seeder des données incohérentes.
- **Confort** : impossible de cibler « mets à jour le CSV des concentrés ».

## 3. Recommandation

Deux options (à trancher) :

### Option A — Paramètre sur la cible existante (minimal)

```makefile
# make update-referential file=fichier_aliments_concentres.csv
update-referential:
	$(DC) exec backend python manage.py seed mapping_all.json $(file)
```

→ nécessite que `manage.py seed` accepte un filtre de fichier (à vérifier).

### Option B — Cible dédiée par référentiel (plus propre)

```makefile
# make update file=fichier_aliments_concentres.csv
update:
	@test -n "$(file)" || (echo "usage: make update file=<csv>" && exit 1)
	$(DC) exec backend python manage.py seed $(file)
```

→ si `manage.py seed` accepte un nom de CSV/mapping directement.

**À vérifier** : la signature de `manage.py seed` (accepte-t-elle un sous-ensemble
d'un mapping, ou un mapping dédié ?). Si chaque CSV a son mapping dédié, l'option
B est directe. Sinon, il faut créer des mappings par catégorie.

## 4. Critères d'acceptation

1. `make update file=fichier_X.csv` re-seed **uniquement** le référentiel X.
2. Les cibles existantes (`update-referential`, etc.) restent fonctionnelles
   (rétro-compatibles).
3. La doc d'exploitation (`documentation/technique/exploitation-deploiement.md`)
   est mise à jour avec la nouvelle commande.

## 5. Estimation

~0,5 j (vérification `manage.py seed` + cible make + doc).
