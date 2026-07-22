# Étude multi-échelle des mécanismes de séparation et de transition vers le sillage instationnaire autour d'obstacles de géométrie variable

*Modélisation continue, simulation numérique et validation par données de référence*

**Statut : brouillon de travail — sections 1 à 9 amorcées avec des résultats réels et validés ; sections 10-12 et annexes à compléter (voir "Prochaines étapes" en fin de document).**

---

## 1. Introduction

L'écoulement d'un fluide visqueux autour d'un obstacle est l'un des problèmes
canoniques de la mécanique des fluides : il combine, dans une configuration
géométriquement simple, l'ensemble des mécanismes physiques qui gouvernent
les écoulements externes — développement d'une couche limite, décollement,
formation de zones de recirculation, transition vers un sillage instationnaire
périodique (allée de von Kármán), et génération de forces aérodynamiques
(traînée, portance). Sa pertinence dépasse largement le cadre académique :
aérodynamique des véhicules et des structures civiles (ponts, bâtiments),
tenue mécanique de structures offshore, biomécanique (écoulement sanguin
autour d'implants), production d'énergie éolienne.

Les approches analytiques (Prandtl, couche limite) ne décrivent correctement
que le régime attaché et échouent dès que le décollement intervient. La
simulation numérique directe reste donc l'outil de référence pour
caractériser quantitativement le décollement et le sillage, en particulier
sur la gamme de Reynolds laminaire (Re ~ 10–200) où l'instabilité de sillage
est bien caractérisée expérimentalement et constitue un cas de validation
exigeant pour un code écrit "from scratch".

## 2. Problématique

**Question principale.** Comment la géométrie d'un obstacle et le nombre de
Reynolds contrôlent-ils les mécanismes de séparation de couche limite, la
formation des zones de recirculation, l'apparition du sillage instationnaire
et les forces aérodynamiques exercées sur l'obstacle ?

**Questions secondaires traitées dans ce document :**
- Influence de la forme (corps profilé vs. corps non profilé, coins vifs vs. courbure continue) sur le coefficient de traînée.
- Rôle du nombre de Reynolds sur l'apparition du détachement tourbillonnaire.
- Validité d'un solveur aux différences finies simplifié, sans maillage adapté à la géométrie, comparé aux données publiées.

## 3. Objectifs

**Objectif général.** Comprendre les mécanismes physiques gouvernant les
écoulements visqueux incompressibles autour d'obstacles de différentes
géométries, à l'aide d'un solveur numérique développé intégralement pour
ce projet.

**Objectifs spécifiques et état d'avancement :**

| Objectif | Statut |
|---|---|
| Établir le modèle mathématique et le non-dimensionnaliser | ✅ Fait (Sec. 5) |
| Développer un solveur numérique en Python | ✅ Fait (Sec. 7) |
| Comparer plusieurs géométries | ✅ Premiers résultats (Sec. 9) — cylindre, carré, triangle, NACA à Re=100 |
| Calculer la traînée, le Cp, la longueur de recirculation | ⚠️ Traînée : fait. Cp et longueur de recirculation : à faire |
| Analyser l'apparition de l'allée de von Kármán | ✅ Observée et quantifiée (Strouhal) pour le cylindre |
| Comparer aux données de la littérature | ⚠️ Fait pour le cylindre (Sec. 9) ; à étendre aux autres géométries |
| Étude de convergence en maillage | ❌ À faire — priorité immédiate |
| Balayage en Reynolds | ❌ À faire (une seule valeur, Re=100, traitée pour l'instant) |

## 4. Revue bibliographique *(à développer)*

Points de référence déjà mobilisés dans la conception du solveur :
- Équations de Navier-Stokes incompressibles et méthode de projection (Chorin, 1968).
- Méthode de frontière immergée par forçage direct (Mohd-Yusof, 1997 ; Fadlun et al., *J. Comput. Phys.*, 2000).
- Résultats de référence pour le cylindre en régime laminaire (Cd, Strouhal) : littérature classique de l'écoulement autour d'un cylindre circulaire (Re < 200).

*À compléter : revue structurée couche limite de Prandtl, décollement, tourbillons de von Kármán, travaux de validation CFD récents.*

## 5. Cadre théorique

**Hypothèses.** Fluide newtonien, incompressible, isotherme, bidimensionnel, viscosité constante.

**Équations.** Conservation de la masse et de la quantité de mouvement (forme adimensionnée, vitesses en U∞, longueurs en D) :

```
∇·u = 0
∂u/∂t + (u·∇)u = -∇p + (1/Re) ∇²u
```

**Nombres sans dimension utilisés :**
- Reynolds : Re = U∞D/ν
- Coefficient de traînée/portance : Cd, Cl = F / (½ ρ U∞² D)
- Nombre de Strouhal : St = f·D/U∞ (fréquence de détachement tourbillonnaire)

## 6. Analyse physique

Les simulations mettent en évidence, pour les quatre géométries étudiées à
Re=100, les mécanismes attendus :
- **Cylindre et carré** : décollement de couche limite de part et d'autre de
  l'obstacle, recirculation, puis détachement alterné de tourbillons
  (allée de von Kármán), signature d'une portance oscillante.
- **Triangle** (face plate présentée à l'écoulement, arête vive) : séparation
  imposée dès les coins vifs de la face amont — sillage plus large,
  oscillation de portance nettement plus marquée, traînée la plus élevée
  des quatre cas.
- **Profil NACA0012** : écoulement resté attaché sur l'essentiel de la corde,
  pas de détachement tourbillonnaire détecté à ce Reynolds — traînée
  très inférieure aux corps non profilés (facteur ~4 par rapport au cylindre).

## 7. Modèle numérique

**Domaine.** Canal bidimensionnel, Lx × Ly = 20D × 10D, obstacle centré à 5D de l'entrée.

**Géométries.** Cylindre, carré, triangle (voir `src/geometry.py`), profil NACA00xx.

**Maillage.** Grille cartésienne uniforme décalée (MAC), 320×160 mailles pour les résultats présentés ici. *Étude de convergence à mener (160×80, 320×160, 640×320).*

**Solveur.**
- Python (NumPy, SciPy uniquement — aucune dépendance externe type FEniCS/OpenFOAM, non disponibles hors ligne pour ce projet).
- Poisson de pression : solveur spectral par DCT (transformée en cosinus discrète), conditions de Neumann homogènes — coût O(N log N), validé par solution manufacturée (erreur < 10⁻⁴, voir `src/poisson.py`).
- Obstacle immergé traité par forçage direct (pas de remaillage nécessaire pour changer de géométrie).

## 8. Campagne numérique

Simulations réalisées à ce stade : Re = 100 uniquement, pour les 4 géométries.
*(Le plan initial prévoyait Re = 10, 20, 50, 100, 150, 200 — le balayage complet reste à faire ; Re=100 a été choisi en premier car il se situe nettement au-dessus du seuil critique de détachement tourbillonnaire pour le cylindre (Re≈47), ce qui permet de valider le comportement instationnaire du solveur.)*

Pour chaque cas : champ de vitesse (u,v), champ de pression, coefficient de traînée Cd(t), coefficient de portance Cl(t).

## 9. Validation

**Cylindre, Re=100 :**

| Grandeur | Ce solveur | Littérature (Re=100) |
|---|---|---|
| Cd | 1.56 ± 0.01 | ≈ 1.3–1.4 |
| St | 0.183 | ≈ 0.16–0.17 |

L'écart de 10 à 15 % est attribué (par ordre probable d'importance) à :
la résolution de maillage encore modeste, l'approximation en escalier de
la frontière circulaire, le confinement latéral (Ly/D = 10, plus resserré
que certaines études de référence), et le schéma temporel explicite
d'ordre 1. Une étude de convergence en maillage est nécessaire avant de
pouvoir conclure quantitativement — c'est la prochaine étape prioritaire.

**Comparatif des quatre géométries (Re=100) :**

| Géométrie | Cd | Écart-type de Cl |
|---|---|---|
| Cylindre | 1.56 | 0.26 |
| Carré | 1.74 | 0.21 |
| Triangle | 2.16 | 0.62 |
| NACA0012 | 0.39 | ≈0 |

Le classement (profilé ≪ cylindre < carré < triangle à face plate) est
qualitativement conforme aux résultats classiques de traînée de forme.

## 10. Analyse des résultats *(à développer)*

*À produire : évolution de Cd et St en fonction du Reynolds une fois le
balayage réalisé ; cartes de longueur de recirculation.*

## 11. Discussion

**Limites du modèle et du solveur** (voir aussi README) :
- Frontière en escalier (staircase) : la géométrie réelle n'est reconstruite qu'au pixel de grille près.
- Parois latérales en glissement libre (pas de couche limite de paroi) — approximation choisie pour isoler l'effet de l'obstacle.
- Absence de raffinement local près de l'obstacle (grille uniforme).
- Une seule valeur de Reynolds traitée à ce stade.

**Perspectives immédiates.** Étude de convergence en maillage ; balayage en
Reynolds (10 à 200) ; calcul du coefficient de pression Cp et de la longueur
de recirculation ; comparaison quantitative des 4 géométries sur toute la
gamme de Reynolds.

## 12. Conclusion *(à rédiger une fois la campagne complète)*

## Annexes

- Code source complet : voir dépôt (`src/`, `scripts/`).
- Auto-test du solveur de Poisson : `src/poisson.py` (exécutable directement).

---

## Prochaines étapes (feuille de route)

1. Étude de convergence en maillage (3 résolutions, cylindre Re=100).
2. Balayage Re = 10, 20, 50, 100, 150, 200 pour les 4 géométries.
3. Calcul du Cp et de la longueur de recirculation.
4. Rédaction des sections 4 (revue bibliographique), 10, 12.
5. Mise en forme finale (40-60 pages), figures haute résolution, dépôt GitHub public avec README complet (déjà rédigé).
