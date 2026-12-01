# Rapport TP — Green IT & CI/CD

## 1. Récupération & Mesure de base
- Fork + clone du repo et remplacement de `npm ci` par `npm i` dans `.github/workflows/nodejs.yml`.
- Suppression temporaire du cache `node_modules` (commit `2464413`).
- **Durée totale sans cache (`intro` #1)** : **1m 13s**.

---

## 2. Optimisation — Cache

### Mise en place
Remise en place du step `actions/cache@v4` sur `node_modules` (commits `6b4b8bb` et `f21de19`).

### Analyse des 2 runs
- **Run #2 (`opti - cache`, cache miss + sauvegarde)** : **1m 17s** (+4s vs baseline, dû à la compression et l'upload du cache en fin de job).
- **Run #3 (`opti - cache 2`, cache hit)** : **1m 07s** (**-6s** vs baseline sans cache, **-10s** vs run #2).
  > *Note : durées totales des runs. Les durées exactes des steps individuels (`npm i` et `Post Cache node_modules`) sont visibles dans les logs détaillés de chaque job sur GitHub Actions.*

### Comment la pipeline évite un cache obsolète ?
La clé de cache utilise le hash du lockfile :
```yaml
key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```
Si `package-lock.json` change (ajout/mise à jour d'une dépendance), le hash change → nouvelle clé → le cache est régénéré automatiquement.

---

## 3. Optimisation — Exécution parallèle

### Mise en place
Séparation du workflow en 3 jobs : `build` (install + cache), puis `test` et `test-nestjs` en parallèle avec `needs: build` (commit `d754e96`).

### Résultats (`opti - Exécution parallèle` #4)
- `build` : **30s**
- `test` : **50s** | `test-nestjs` : **48s** (en parallèle)
- **Durée totale** : **1m 24s** (vs **1m 07s** en 1 seul job avec cache → **+17s, aucun gain de temps**).
- **Temps machine cumulé** : 30s + 50s + 48s = **2m 08s** (presque **2× plus de ressources** consommées).

### Conclusion
Sur ce projet, les tests sont courts (~20s) et l'overhead de chaque VM (~30s de checkout + setup + cache + `npm i`) annule le gain du parallélisme. Paralléliser n'est rentable que lorsque les suites de tests sont longues.

---

## 4. Optimisation — Tests conditionnels

### Mise en place
Ajout de `dorny/paths-filter@v3` dans `build` et de conditions `if:` sur `test` (`example-application/**`) et `test-nestjs` (`recipes/nestjs/**`).

### Comparaison des runs
| Run | Modification | `build` | `test` | `test-nestjs` | Durée totale |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **#6** (`c144746`) | Aucun des 2 dossiers | 24s | *skipped* | *skipped* | **26s** |
| **#7** (`eda0ba1`) | `recipes/nestjs/` | 23s | *skipped* | 50s | **1m 18s** |
| **#8** (`35ea52f`) | `example-application/` | 27s | 54s | *skipped* | **1m 27s** |
| **#9** (`6caec9c`) | Les 2 dossiers | 27s | 63s | 39s | **1m 34s** |

### Conclusion
- Quand **aucun dossier applicatif** n'est touché, on tombe à **26s** (**-58s** vs exécution parallèle).
- Quand **1 seul dossier** est modifié, on économise une VM complète (1 job de test skippé).
- Quand **les 2 dossiers** sont modifiés, tous les jobs tournent (**1m 34s**).


