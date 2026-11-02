# Modélisation : outil d’intendance du camp (Troupe des Hérons)

## Déclaration d’usage de l’IA

- **Outil :** Claude Sonnet 5.5 (Anthropic), utilisé le 02/11/2026.

- **Ce que l’IA a produit (aide ponctuelle) :** L'IA m'a servi d'outil d'assistance en fin de travail pour : 
    - La relecture et la correction des fautes d'orthographe ;
    - L'amélioration de la mise en forme globale du texte ;
    - La reformulation et le perfectionnement de la tournure de certaines phrases ;
    - L'aide à l'amélioration visuelle des diagrammes à partir de mes propres schémas.

- **Ce que j’ai fait moi-même :** J'ai conçu et rédigé l'ensemble du projet. J'ai réalisé les premiers brouillons de tous les diagrammes (Use Case, classes, séquence), rédigé la fiche Use Case F-03 et apporté les justifications techniques à partir du cahier des charges et du cours de modélisation.

- **Analyse réflexive :** L'utilisation de l'IA a été strictement limitée à la forme et à la finition du document. Cela m'a permis de gagner du temps sur les aspects rédactionnels et de mise en page tout en conservant la maîtrise totale du fond, de la logique du projet et des choix de modélisation.

## 1. Démarche

La modélisation traduit le cahier des charges (le « quoi ») en diagrammes (le « comment »). Les diagrammes sont faits dans l’ordre suivant, car chacun nourrit le suivant :

1. **Use Case** : à partir des profils utilisateurs, du périmètre et des fonctionnalités F-01 à F-07 du cahier des charges.
2. **Fiche Use Case F-03** : à partir de la description, des exigences EF-03.x et des règles RM-01 et RM-02.
3. **Diagramme de classes du domaine** : à partir de la section Données (D-01 à D-07) et des règles métier. Une donnée devient une classe, ses détails deviennent des attributs.
4. **Diagramme de séquence F-03** : à partir du scénario de la fiche, avec uniquement des objets du diagramme de classes.
5. **Mise à jour du diagramme de classes** : les méthodes sont ajoutées à partir des messages du diagramme de séquence.

Pour garder les diagrammes lisibles, plusieurs éléments ont été volontairement laissés de côté (voir « Choix de conception »).

## 2. Diagramme Use Case

<img width="648" height="648" alt="usecase" src="https://github.com/user-attachments/assets/8489b33c-6562-48bd-93ee-e3da551b5c54" />

**Justification**

- **Un seul acteur, l’intendante :** c’est la seule utilisatrice de l’outil (cahier des charges, section 2.2).
- **Le chef de troupe n’apparaît pas :** il n’utilise pas l’outil, il peut seulement donner son accord sur la validation. Un acteur sans use case n’a pas sa place dans le diagramme.
- **Un use case par fonctionnalité F-01 à F-07**, avec le même identifiant que dans le cahier des charges.
- **Pas de relation include ou extend :** les dépendances entre fonctionnalités sont des dépendances de données (par exemple, F-06 utilise les quantités calculées par F-03), pas des comportements communs. Elles restent décrites dans le cahier des charges.

## 3. Fiche Use Case F-03 : Calculer les quantités à acheter - Schraepen Baptiste

| Rubrique | Contenu | Cahier des charges |
| --- | --- | --- |
| Acteur | Intendante | F-03 |
| Précondition | Les produits et les recettes sont encodés. Le menu du camp est composé. | F-01, F-02 |
| Scénario nominal | 1. L’intendante indique le nombre de personnes de chaque tranche d’âge.<br>2. Elle demande le calcul des quantités.<br>3. Le système calcule le nombre de portions à partir des effectifs et des coefficients de portion.<br>4. Le système calcule, pour chaque repas, la quantité de chaque produit à partir des recettes.<br>5. Le système additionne les quantités de chaque produit sur tous les repas.<br>6. Le système affiche la quantité totale à acheter pour chaque produit, avec son unité. | Description de F-03, EF-03.1 (étape 1), EF-03.2 et RM-02 (étape 3), EF-03.3 et RM-01 (étape 4), EF-03.4 (étape 5), EF-03.6 (étape 6) |
| Alternative 2a | L’intendante modifie les effectifs ou le menu après un premier calcul : le système recalcule les quantités. | EF-03.5 |
| Postcondition | Les quantités totales à acheter pour chaque produit sont calculées et consultables par l’intendante. Elles servent de base à F-04 et F-06. | EF-03.6 |

Le cahier des charges ne prévoit aucun cas de refus pour F-03 : la fiche n’en invente donc pas.

## 4. Diagramme de classes du domaine

<img width="824" height="897" alt="classes_domaine" src="https://github.com/user-attachments/assets/3617a43d-9c2b-4069-8e19-e466ff2310bd" />

**Lien avec le cahier des charges**

| Classe | Origine dans le cahier des charges |
| --- | --- |
| Camp | D-04 (date de début du camp), RM-09 (budget par personne et par jour) |
| TrancheAge | D-03 (effectifs), RM-02 (coefficients de portion) |
| Jour | D-04 (12 jours, indicateur de forte chaleur annoncée), RM-05 |
| Repas | D-04 (repas de chaque jour) |
| Recette | D-01 |
| IngredientRecette | D-01, RM-01 (quantité pour une personne) |
| Produit | D-02, RM-03 (frais ou sec), RM-06 (magasin) |
| Ticket | D-05 |
| StockRestant | D-06 |

**Choix de conception**

- **Camp est la classe racine.** Les tranches d’âge, les jours, les tickets et le stock n’existent que pour un camp donné : ce sont des compositions.
- **Recette et Produit ne sont pas rattachés au camp**, car ils sont réutilisés d’une année à l’autre (voir Q-13 du cahier des charges).
- **IngredientRecette** porte la quantité par personne (RM-01) et le lien vers le produit. Il n’a pas de sens en dehors de sa recette, d’où la composition.
- **Repas et Recette : relation multiple des deux côtés**, car une recette peut être servie à plusieurs repas et un repas peut comporter plusieurs recettes (à confirmer, Q-05).
- **Le budget (D-07) n’est pas une classe :** ce sont des valeurs calculées (total dépensé, budget restant) à partir des tickets. Elles seront des méthodes de Camp quand F-06 sera modélisée.
- **Les courses, la commande au grossiste et les listes de courses ne sont pas des classes :** ce sont des résultats calculés par F-04 et F-05, pas des données saisies (D-01 à D-07). On les ajoutera si leur diagramme de séquence le justifie.
- **TypeProduit, Magasin et TypeRepas** sont des types à valeurs fixes, indiqués dans la note du diagramme.
- **Classes du domaine uniquement :** aucune classe d’interface, et aucune ne communique avec l’utilisateur (pas de `print` ni de `input`).

## 5. Diagramme de séquence F-03 - Schraepen Baptiste

<img width="1096" height="1036" alt="sequence_f03" src="https://github.com/user-attachments/assets/c8af2caa-2e6b-45ab-8224-81dc45a76045" />

**Lien entre les messages et les exigences**

| Message | Exigence |
| --- | --- |
| 1. definir_effectif(nombre) | EF-03.1 |
| 2. calculer_quantites() | Étape 2 de la fiche : déclenche le calcul (relancé pour un recalcul, EF-03.5) |
| 3. nb_portions() et portions() | EF-03.2 (RM-02) |
| 4. tous_les_repas() et 6. additionner par produit | EF-03.4 |
| 5. quantites(nb_portions) et quantite(nb_portions) | EF-03.3 (RM-01) |
| 7. quantités totales par produit | EF-03.6 |

**Choix de conception**

- **Camp coordonne le calcul** : il connaît les tranches et tous les repas. Chaque classe calcule ce qu’elle connaît : la tranche calcule ses portions, la recette et l’ingrédient calculent leurs quantités.
- **Le nombre de portions est calculé une seule fois** (message 3) et transmis ensuite aux repas.
- **Le recalcul (EF-03.5)** consiste à relancer `calculer_quantites()` après modification des effectifs ou du menu, ce qui n’exige pas de diagramme à part.
- **Jour n’apparaît pas** : `tous_les_repas()` parcourt les jours à l’intérieur de Camp, ce qui évite une ligne de vie de plus.

## 6. Diagramme de classes mis à jour (avec méthodes)

<img width="935" height="1035" alt="classes_methodes" src="https://github.com/user-attachments/assets/52711535-61cb-4e06-8671-f4edfb2ba9fb" />

Les méthodes ajoutées viennent des messages du diagramme de séquence F-03 :

| Classe | Méthodes ajoutées |
| --- | --- |
| Camp | `nb_portions()`, `tous_les_repas()`, `calculer_quantites()` |
| TrancheAge | `definir_effectif(nombre)`, `portions()` |
| Repas | `quantites(nb_portions)` |
| Recette | `quantites(nb_portions)` |
| IngredientRecette | `quantite(nb_portions)` |

Les méthodes des autres fonctionnalités seront ajoutées avec leurs propres diagrammes de séquence.

## 7. Limites et points ouverts

- Seule la fonctionnalité F-03 a un diagramme de séquence à ce stade.
- **Q-01 :** les tranches d’âge ne couvrent pas les jeunes de 17 ans ni de moins de 12 ans ; le modèle suppose trois tranches (12-13 ans, 14-16 ans, adultes).
- **Q-05 :** la liste exacte des repas par jour n’est pas connue, d’où `TypeRepas` à confirmer.
- **Q-09 :** on ne sait pas si le budget du camp est calculé ou saisi ; le modèle garde `budget_par_personne_par_jour` dans Camp.
- Les diagrammes d’architecture ne sont pas inclus, car ils ne figurent pas dans la consigne de cette étape.

## Fichiers sources

Les diagrammes sont écrits en PlantUML (dossier `sources/`) et exportés en PNG (dossier `images/`).
