# Spécifications PRE/POST

## Déclaration d’usage de l’IA

- **Outil :** Claude Sonnet (Anthropic), utilisé le 09/11/2026.
- **Ce que j'ai fait moi-même :** J'ai conçu et rédigé l'ensemble des spécifications PRE/POST, défini les tableaux d’entrées/sorties de ma partie en me basant sur le diagramme de classes, la fiche F-03 et les règles RM-01/RM-02. J'ai écrit l'intégralité du code des méthodes de manière autonome sans recours à l'IA, conformément à la consigne du MVP.
- **Ce que l’IA a produit :** Je m'en suis juste servi comme assistant pour repasser sur le texte : corriger les fautes d'orthographe, poser une mise en forme propre et reformuler deux-trois phrases un peu lourdes.
- **Analyse réflexive :** L'outil m'a simplement permis d'optimiser le temps passé sur la rédaction et d'aller plus vite sur la mise en forme.

Dans les tableaux, les valeurs décimales sont comparées à 10⁻⁹ près, à cause des arrondis des nombres à virgule en Python.

## Schraepen Baptiste

Les trois méthodes ci-dessous viennent de la fonctionnalité F-03 (calculer les quantités à acheter). Leurs signatures sont celles du diagramme de classes mis à jour.

### 1. `Camp.nb_portions()`

**Signature :** `def nb_portions(self) -> float`

**Code :** [lien vers la méthode sur le repository, à compléter]

**Valeurs d’entrée et de sortie**

| Cas | Entrée (tranches d’âge du camp) | Sortie attendue |
| --- | --- | --- |
| Effectifs de l’exemple | 12-13 ans : 15 (coefficient 0,8) ; 14-16 ans : 20 (coefficient 1,1) ; adultes : 9 (coefficient 1,0) | 43,0 |
| Effectifs modifiés | 12-13 ans : 14 ; 14-16 ans : 21 ; adultes : 9 | 43,3 |
| Camp sans personne | tous les effectifs à 0 | 0,0 |
| Adultes seulement | 12-13 ans : 0 ; 14-16 ans : 0 ; adultes : 9 | 9,0 |

**PRE**

- Le camp compte au moins une tranche d’âge.
- Pour chaque tranche, `effectif >= 0` et `coefficient_portion >= 0`.

**POST**

- Retourne la somme, pour chaque tranche d’âge du camp, de `effectif × coefficient_portion` (RM-02). Le résultat est supérieur ou égal à 0.
- Le camp et ses tranches d’âge ne sont pas modifiés.

### 2. `Recette.quantites(nb_portions)`

**Signature :** `def quantites(self, nb_portions: float) -> dict[Produit, float]`

**Code :** [lien vers la méthode sur le repository, à compléter]

**Valeurs d’entrée et de sortie**

| Cas | Entrée | Sortie attendue |
| --- | --- | --- |
| Cas courant | Recette « Spaghetti bolognaise » (0,1 kg de spaghetti et 0,15 kg de tomates par personne), `nb_portions = 43` | `{spaghetti: 4,3 ; tomates: 6,45}` |
| Portions décimales | Même recette, `nb_portions = 43,3` | `{spaghetti: 4,33 ; tomates: 6,495}` |
| Aucune portion | Même recette, `nb_portions = 0` | `{spaghetti: 0,0 ; tomates: 0,0}` |
| Même produit deux fois | Recette « Pain grillé » avec deux ingrédients « pain » de 0,05 kg chacun, `nb_portions = 10` | `{pain: 1,0}` |

**PRE**

- `nb_portions >= 0`.
- La recette contient au moins un ingrédient (multiplicité 1..* du diagramme de classes).

**POST**

- Retourne un dictionnaire dont les clés sont exactement les produits des ingrédients de la recette.
- La valeur de chaque produit est la somme, sur les ingrédients de la recette portant sur ce produit, de `quantite_par_personne × nb_portions` (RM-01).
- La recette n’est pas modifiée.

### 3. `Camp.calculer_quantites()`

**Signature :** `def calculer_quantites(self) -> dict[Produit, float]`

**Code :** [lien vers la méthode sur le repository, à compléter]

**Valeurs d’entrée et de sortie**

Dans tous les cas ci-dessous, les effectifs sont ceux de l’exemple (15, 20 et 9 personnes), soit 43 portions, sauf indication contraire.

| Cas | Entrée (menu du camp) | Sortie attendue |
| --- | --- | --- |
| Une recette servie deux fois | « Spaghetti bolognaise » (0,1 kg de spaghetti et 0,15 kg de tomates par personne) au souper des jours 3 et 7 | `{spaghetti: 8,6 ; tomates: 12,9}` |
| Deux recettes au même repas | Au souper du jour 3 : « Spaghetti bolognaise » et « Salade de pâtes » (0,06 kg de spaghetti par personne) | `{spaghetti: 6,88 ; tomates: 6,45}` |
| Effectifs modifiés | Même menu que le premier cas, avec 14, 21 et 9 personnes (43,3 portions) | `{spaghetti: 8,66 ; tomates: 12,99}` |
| Repas sans recette | Le premier cas, plus un repas du jour 4 sans aucune recette | `{spaghetti: 8,6 ; tomates: 12,9}` |
| Menu vide | Aucun repas du camp n’a de recette | `{}` |

**PRE**

- Les conditions de `nb_portions()` sont respectées (au moins une tranche d’âge, effectifs et coefficients supérieurs ou égaux à 0).
- Les conditions de `Recette.quantites()` sont respectées pour chaque recette du menu.

**POST**

- Retourne un dictionnaire dont les clés sont exactement les produits utilisés dans au moins une recette d’au moins un repas du camp.
- Pour chaque produit, la valeur est la somme, sur tous les repas du camp, de la quantité de ce produit calculée avec `nb_portions()` (EF-03.3 et EF-03.4).
- Un produit absent du menu n’apparaît pas dans le résultat.
- Le camp, ses effectifs et son menu ne sont pas modifiés.