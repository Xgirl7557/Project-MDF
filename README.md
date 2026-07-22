# Écoulements visqueux autour d'obstacles : séparation, sillage instationnaire et traînée

Solveur Navier-Stokes 2D incompressible, écrit intégralement en Python
(NumPy/SciPy, sans dépendance externe de type FEniCS/OpenFOAM), pour
étudier la séparation de couche limite et la formation du sillage
tourbillonnaire derrière des obstacles de géométrie variable.

**Statut : projet en cours.** Ce dépôt contient un solveur validé et les
premiers résultats comparatifs (Re=100, 4 géométries). Les sections
manquantes (étude de convergence en maillage, balayage complet en
Reynolds, comparaison quantitative détaillée à la littérature) sont
listées dans `report/rapport.md`, section "Prochaines étapes".

## Méthode numérique

- **Grille** : MAC (Marker-and-Cell) décalée, différences finies d'ordre 2 en espace.
- **Intégration temporelle** : méthode de projection de Chorin (pas fractionnaire),
  advection-diffusion explicite + projection de pression.
- **Poisson de pression** : solveur spectral rapide par transformée en cosinus
  discrète (DCT), conditions de Neumann homogènes — `src/poisson.py`.
- **Obstacle immergé** : méthode de forçage direct (*direct forcing*,
  Mohd-Yusof 1997 ; Fadlun et al., *J. Comput. Phys.* 2000) — pas besoin
  de maillage adapté à la géométrie ; la traînée/portance sont calculées
  directement à partir de la correction de forçage (3ᵉ loi de Newton).
- **Géométries** : cylindre, carré, triangle (coin vif face à l'écoulement),
  profil NACA00xx (voir `src/geometry.py`).

## Validation

Cylindre, Re=100 (référence : littérature classique donne Cd≈1.3–1.4,
St≈0.16–0.17) :

| Grandeur | Ce code | Littérature |
|---|---|---|
| Cd | 1.56 ± 0.01 | ~1.3–1.4 |
| St (Strouhal) | 0.183 | ~0.16–0.17 |

L'écart (~10-15%) est cohérent avec un maillage encore modeste (320×160)
et un schéma d'ordre 1 en temps ; une étude de convergence en maillage
est la priorité immédiate (voir rapport).

## Résultats comparatifs (Re=100)

| Géométrie | Cd | Écart-type Cl (oscillation) |
|---|---|---|
| Cylindre | 1.56 | 0.26 |
| Carré | 1.74 | 0.21 |
| Triangle | 2.16 | 0.62 |
| NACA0012 | 0.39 | ~0 (écoulement attaché) |

![Comparaison des sillages](figures/comparison_re100.png)

## Installation

```bash
pip install -r requirements.txt
```

## Reproduire les résultats

```bash
# test du solveur de Poisson (auto-test avec solution manufacturée)
python3 src/poisson.py

# lancer un cas
python3 scripts/run_case.py --shape cylinder --Re 100 --steps 8000
python3 scripts/run_case.py --shape square   --Re 100 --steps 6000
python3 scripts/run_case.py --shape triangle --Re 100 --steps 6000
python3 scripts/run_case.py --shape naca     --Re 100 --steps 6000
```

Les résultats (`.npz` : champs u,v,p, historique Cd/Cl) sont écrits dans `data/`.

## Structure du dépôt

```
src/
  grid.py       grille MAC décalée
  geometry.py   masques d'obstacles (cylindre, carré, triangle, NACA)
  poisson.py    solveur de Poisson rapide (DCT, Neumann)
  solver.py     solveur Navier-Stokes (projection + forçage direct)
scripts/
  run_case.py   script de lancement paramétrable
figures/        figures générées
data/           champs et historiques de force sauvegardés (.npz)
report/         rapport scientifique (en cours de rédaction)
```

## Limites connues (à traiter dans le rapport, section Discussion)

- Approximation "en escalier" (*staircase*) de la frontière : les cellules
  sont classées solide/fluide en tout-ou-rien, sans reconstruction
  sous-maille de la frontière réelle.
- Parois latérales en glissement libre plutôt que non-glissantes
  (approximation standard pour isoler l'effet de l'obstacle du confinement).
- Schéma d'advection centré d'ordre 2 sans limiteur : peut introduire de
  légères oscillations numériques à grand nombre de Reynolds (au-delà de
  ceux étudiés ici).
- Pas de convergence en maillage encore réalisée (prochaine étape).
