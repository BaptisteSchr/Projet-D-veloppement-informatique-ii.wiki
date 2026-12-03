# Cahier des charges - Outil d’intendance du camp d’été de la Troupe des Hérons

# Informations sur le document

- **Titre :** Cahier des charges - Outil d’intendance du camp d’été de la Troupe des Hérons
- **Auteurs :** Schraepen Baptiste - Paquay Pablo - Dubois Augustin - Guiot Gaëtan
- **Client :** Troupe des Hérons, représentée par Mme Célestine Delhaye, intendante
- **Date de validation par le client :** le résumé du périmètre a été validé par Mme Delhaye au cours des échanges (date à compléter) ; validation du cahier des charges complet : en attente

**Historique des versions**

| Version | Date | Modifications apportées |
| --- | --- | --- |
| 0.1 | 18/10/2026 | Première version complète, rédigée à partir des échanges avec la cliente et du template du cours |

## Déclaration d’usage de l’IA

- **Outil :** Claude Sonnet 5.5 (Anthropic), utilisé le 18/10/2026.
- **Préparation des échanges avec la cliente :** l’IA a aidé à la reformulation de certains messages envoyés à Mme Delhaye et à analyser ses réponses.
- **Rédaction :** aide à la reformulation de certaines phrases pour gagner en clarté.
- **Mise en forme :** optimisation de la mise en page Markdown du cahier des charges sur base de la Template donnée sur le Moodle du cours.
- **Correction linguistique :** vérification et correction des potentielles fautes d'orthographe et de grammaire.

## Conventions d’identification

Chaque élément du cahier des charges reçoit un identifiant unique, utilisé partout dans le document (exigences, critères d’acceptation, tests, issues GitHub, recette).

| Élément | Format | Exemple |
| --- | --- | --- |
| Objectif | O-xx | O-01 |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |
| Question ouverte | Q-xx | Q-05 |

# 1. Contexte

## 1.1. Présentation du client / de l’entreprise

La Troupe des Hérons est une troupe scoute qui organise un camp d’été de douze jours, sous tente, en juillet. L’intendance du camp est assurée par Mme Célestine Delhaye, intendante de la troupe : elle prépare les menus, calcule les quantités à acheter et fait les courses.

**Contexte métier et enjeux**

- 44 personnes sont à nourrir pendant 12 jours : 35 éclaireurs, 8 animateurs et l’intendante.
- Le camp se déroule sous tente, sans frigo : une seule grande glacière de camping (environ 80 litres), dont les pains de glace sont remplacés tous les deux jours.
- Le budget est serré : 6,50 € par personne et par jour, soit 3 432 € pour tout le camp (RM-09).
- Principe de la cliente : ne pas gaspiller.

## 1.2. Présentation du projet

**Situation actuelle**

L’intendante part d’un cahier à spirale qui contient une quarantaine de recettes, avec les quantités pour une personne. Elle monte les menus des douze jours, puis utilise un fichier Excel pour multiplier chaque ingrédient par le nombre de portions. Elle ajuste ensuite les portions à la main selon l’âge et calcule quels produits frais acheter, deux jours avant de les servir. Elle fait ses courses dans deux magasins : le supermarché (une course de frais tous les deux jours pendant le camp) et le grossiste (le sec, commandé avant le camp). Elle note ses dépenses sur ses tickets de caisse et dans son cahier. Les restes éventuels sont resservis au goûter ou au souper du lendemain.

**Problèmes posés par la situation actuelle**

- Le travail est très long : au moins deux semaines à temps plein avant le camp, sans compter les nuits passées à réviser les listes.
- Les portions sont ajustées à la main, ce qui provoque des erreurs de calcul et des achats de dernière minute (pain, lait, fruits).
- L’an dernier, le budget a été dépassé de 400 €, à cause de la viande jetée et des achats de dernière minute.
- L’an dernier, de la viande achetée trois jours avant le repas n’a pas tenu : il faisait très chaud et la glacière n’a pas gardé le froid assez longtemps. Une partie a été jetée. La cliente avait acheté plus tôt que prévu parce qu’elle manquait de temps pour préparer le camp.

**Parties prenantes**

| Partie prenante | Rôle |
| --- | --- |
| Mme Célestine Delhaye, intendante | Cliente, utilisatrice principale, valide la livraison |
| Chef de troupe | Donne son accord sur la validation si nécessaire ; son rôle exact reste à préciser (Q-12) |
| Équipe de quatre étudiants | Prestataire : rédaction du cahier des charges et réalisation de l’outil |

**Grandes lignes du projet**

Le projet consiste à réaliser un outil utilisable sur ordinateur portable, sans connexion internet. Il permet à l’intendante d’encoder ses recettes et ses menus, puis de calculer les quantités à acheter selon l’âge des participants, de planifier les achats, d’estimer le coût et de suivre son budget, et de consulter le stock restant à mi-camp. L’intendante reste maîtresse de ses recettes : elle les encode elle-même.

## 1.3. Objectifs du projet

| ID | Objectif | Mesure | Situation de départ |
| --- | --- | --- | --- |
| O-01 | Respecter le budget du camp (RM-09) | Le total dépensé à la fin du camp ne dépasse pas 3 432 € | Dépassement de 400 € l’an dernier |
| O-02 | Ne plus jeter de produits frais achetés trop tôt | Aucun produit frais acheté plus de deux jours avant son service (RM-04) ; cible (proposé) : aucun produit frais jeté pour cette raison | Une partie de la viande jetée l’an dernier |
| O-03 | Réduire le temps de préparation (menus, calculs, listes de courses) | Temps total de préparation relevé par l’intendante ; cible (proposé) : au plus une semaine | Au moins deux semaines à temps plein, plus des nuits |
| O-04 | Supprimer les achats de dernière minute dus à des portions mal calculées | Nombre d’achats de dernière minute dus à une erreur de quantités, relevé par l’intendante après le camp ; cible (proposé) : aucun | Pain, lait et fruits achetés en urgence l’an dernier |

**Plus-value pour la cliente :** un budget respecté (le dépassement de 400 € de l’an dernier évité), moins de gaspillage de produits frais et un temps de préparation fortement réduit.

**Risques en cas de non-réalisation :** nouveau dépassement de budget, nouvelle perte de produits frais par forte chaleur, et une préparation qui reste très longue et épuisante pour l’intendante.

**Alternative possible :** améliorer le fichier Excel actuel, au prix d’un travail qui resterait en grande partie manuel, notamment pour le délai des produits frais.

# 2. Description générale

## 2.1. Vue d’ensemble du produit et de son environnement

- **Systèmes existants :** le cahier à spirale, le fichier Excel actuel et les tickets de caisse. Aucun échange automatique avec ces éléments n’est demandé : l’intendante encode elle-même ses recettes et ses tickets.
- **Interfaces :** aucune interface avec un autre système n’est demandée.
- **Environnement d’utilisation :** l’outil est utilisé avant le camp sur l’ordinateur portable de l’intendante, et ponctuellement sur place, dans la tente d’intendance. Au camp, il n’y a pas de prise électrique fiable (une batterie externe sert à charger les téléphones) et l’accès à internet est très lent.

## 2.2. Profils utilisateurs (acteurs)

| Profil | Attentes | Familiarité avec l’informatique | Contraintes particulières |
| --- | --- | --- | --- |
| **Intendante** (Mme Delhaye) | Savoir ce qu’il faut acheter, quand et combien ça coûte ; suivre le budget ; vérifier le stock à mi-camp ; obtenir des listes de courses triées | Utilise Excel ; n’est pas développeuse | Souvent les mains occupées sur place ; préfère l’ordinateur portable, parfois le téléphone s’il est chargé ; ne veut pas rester bloquée en plein camp si l’outil tombe en panne |
| **Chef de troupe** | Aucune utilisation directe prévue | - | Peut être sollicité pour donner son accord sur la validation (Q-12) |

La présence d’autres utilisateurs éventuels est une question ouverte (Q-16).

## 2.3. Périmètre

**Inclus :** les fonctionnalités F-01 à F-07 décrites en section 3.

**Exclus (confirmé par la cliente) :**

- la gestion des inscriptions ;
- la comptabilité de l’unité ;
- l’encodage des recettes par l’équipe : l’intendante les encode elle-même ;
- le calcul automatique du stock restant : l’intendante compte et encode elle-même ce qu’il reste.

## 2.4. Règles métier

| ID | Règle |
| --- | --- |
| RM-01 | Les quantités indiquées dans une recette sont valables pour une personne (une portion). |
| RM-02 | Les portions dépendent de l’âge : 0,8 portion pour un jeune de 12-13 ans, 1,1 portion pour un jeune de 14-16 ans, 1 portion pour un adulte. |
| RM-03 | Sont des produits frais : la viande, le lait, les yaourts, le beurre, les œufs, les légumes, les fruits et le pain. Les autres produits sont des produits secs (à confirmer pour certains produits, voir Q-14). |
| RM-04 | Un produit frais est acheté au plus deux jours avant le repas où il est servi. |
| RM-05 | Lorsqu’une température supérieure à 30 °C est annoncée, les produits frais sont achetés la veille du repas, même si cela demande une course supplémentaire. |
| RM-06 | En règle générale, les produits frais sont achetés au supermarché et les produits secs chez le grossiste. |
| RM-07 | Le grossiste exige une commande deux semaines à l’avance : la commande du sec est passée environ deux semaines avant le début du camp (mi-juin). |
| RM-08 | Pendant le camp, une course de frais a lieu tous les deux jours, soit six courses sur les douze jours. |
| RM-09 | Le budget est de 6,50 € par personne et par jour, repas, goûter et petit-déjeuner compris : 6,50 € × 44 personnes × 12 jours = 3 432 €. |

## 2.5. Données

**D-01 Recette**

- Contenu : nom de la recette et liste des produits (D-02) avec la quantité nécessaire pour une personne (RM-01).
- Volume : environ 40 recettes.
- Origine : saisie par l’intendante, à partir de son cahier.
- Conservation : les recettes sont réutilisées d’une année à l’autre ; durée exacte à confirmer (Q-13). Confidentialité : faible.

**D-02 Produit**

- Contenu : nom, unité de mesure, type (frais ou sec, RM-03), magasin d’achat (supermarché ou grossiste, RM-06), rayon, prix unitaire.
- Volume : non communiqué (Q-06).
- Origine : saisie par l’intendante ; les prix viennent de ses tickets de caisse et de sa connaissance du supermarché (Q-07).
- Conservation : d’une année à l’autre, avec mise à jour des prix (Q-13). Confidentialité : faible.

**D-03 Effectifs**

- Contenu : nombre de personnes pour chaque tranche d’âge (12-13 ans, 14-16 ans, adultes). Cette année : 44 personnes, dont 35 éclaireurs et 9 adultes. Le référentiel ne contient que des effectifs, aucun nom de participant.
- Volume : 3 valeurs par camp.
- Origine : saisie par l’intendante, à partir de la liste des âges qu’elle doit encore transmettre (Q-01).
- Conservation : le temps du camp concerné, renouvelé chaque année. Confidentialité : faible, car aucune donnée nominative n’est enregistrée.

**D-04 Menu**

- Contenu : date de début du camp ; pour chacun des 12 jours, les repas et la ou les recettes servies à chaque repas (D-01) ; indicateur de forte chaleur annoncée (plus de 30 °C) pour chaque jour.
- Volume : 12 jours par camp.
- Origine : saisie par l’intendante.
- Conservation : à confirmer (Q-13). Confidentialité : faible.

**D-05 Ticket de caisse**

- Contenu : date, magasin et montant (Q-08).
- Volume : au moins 7 par camp (6 courses de frais et la commande du sec), davantage en cas d’achats imprévus.
- Origine : saisie par l’intendante, à partir de ses tickets.
- Conservation : à confirmer (Q-13). Confidentialité : faible.

**D-06 Stock restant**

- Contenu : produit (D-02), quantité restante, date du comptage.
- Volume : un enregistrement par produit compté.
- Origine : comptage manuel de l’intendante à mi-camp, dans la tente d’intendance.
- Conservation : le temps du camp concerné. Confidentialité : faible.

**D-07 Budget du camp**

- Contenu : budget total (RM-09), total dépensé (somme des montants des tickets D-05), budget restant.
- Volume : une valeur par camp.
- Origine : calculée par le système (Q-09).
- Conservation : à confirmer (Q-13). Confidentialité : faible.

| Donnée | Opération | Acteur | Fonctionnalité |
| --- | --- | --- | --- |
| D-01 Recette | Créer, modifier | Intendante | F-01 |
| D-01 Recette | Consulter | Intendante | F-01, F-02 |
| D-02 Produit | Créer, modifier | Intendante | F-01 |
| D-02 Produit | Consulter | Intendante | F-01, F-03, F-04, F-05, F-06 |
| D-03 Effectifs | Saisir, modifier | Intendante | F-03 |
| D-03 Effectifs | Consulter | Intendante | F-03, F-06 |
| D-04 Menu | Créer, modifier | Intendante | F-02, F-04 |
| D-04 Menu | Consulter | Intendante | F-02, F-03, F-04, F-05 |
| D-05 Ticket de caisse | Créer, corriger | Intendante | F-06 |
| D-05 Ticket de caisse | Consulter | Intendante | F-06 |
| D-06 Stock restant | Encoder, modifier | Intendante | F-07 |
| D-06 Stock restant | Consulter | Intendante | F-07 |
| D-07 Budget du camp | Consulter (valeurs calculées) | Intendante | F-06 |

# 3. Exigences

## 3.1. Exigences fonctionnelles

### Vue d’ensemble

| ID | Fonctionnalité | Acteur(s) | Priorité (proposé) | MVP |
| --- | --- | --- | --- | --- |
| F-01 | Encoder les recettes et les produits | Intendante | Indispensable | Oui |
| F-02 | Composer les menus | Intendante | Indispensable | Oui |
| F-03 | Calculer les quantités à acheter | Intendante | Indispensable | Oui |
| F-04 | Planifier les achats | Intendante | Indispensable | Non |
| F-05 | Générer les listes de courses | Intendante | Souhaitable | Non |
| F-06 | Estimer le coût et suivre le budget | Intendante | Indispensable | Oui |
| F-07 | Consulter le stock restant | Intendante | Souhaitable | Non |

Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet). F-03, F-04 et F-06 correspondent à la demande principale de la cliente (savoir ce qu’il faut acheter, quand, et combien ça coûte) ; F-01 et F-02 sont nécessaires pour alimenter ces calculs ; F-05 et F-07 répondent à des besoins exprimés par la cliente, mais moins centraux.

### Minimum Viable Product

**MVP (proposé) : F-01, F-02, F-03 et F-06.**

- **Valeur pour la cliente :** elle a déclaré que, sans le calcul des quantités et du budget, l’outil ne lui est d’aucune aide. Ces fonctionnalités sont donc le minimum qui lui apporte une plus-value.
- **Cohérence :** F-01 et F-02 fournissent à F-03 et F-06 les produits, les recettes et les menus dont ils ont besoin.
- **Rapidité de développement :** le MVP ne contient ni la planification des achats (F-04), ni les listes de courses triées (F-05), ni le stock (F-07).
- **Vérification rapide :** l’intendante pourra comparer les quantités et les coûts calculés avec ses propres calculs de l’an dernier, et vérifier ainsi très vite que l’outil répond au besoin.
- **Limite connue :** le MVP ne contrôle pas encore le délai de deux jours des produits frais (F-04), qui est la cause de la viande jetée l’an dernier. F-04 est donc la première fonctionnalité à ajouter après le MVP.

### F-01 — Encoder les recettes et les produits

**Acteur(s) :** intendante

**Priorité :** indispensable

#### Description

L’intendante encode elle-même ses recettes (environ 40) et les produits qu’elles utilisent, à l’aide d’un modèle clair, afin de ne plus tout recalculer à la main. Chaque produit porte les informations nécessaires aux calculs et aux achats : unité, type (frais ou sec), magasin, rayon et prix. Chaque recette indique, pour chaque produit, la quantité nécessaire pour une personne.

#### Exigences

- EF-01.1 Le système permet à l’intendante de créer un produit en indiquant son nom et son unité de mesure (D-02).
- EF-01.2 Le système exige que l’intendante indique si un produit est frais ou sec (RM-03, D-02).
- EF-01.3 Le système permet d’indiquer le magasin d’achat d’un produit : supermarché ou grossiste (RM-06, D-02).
- EF-01.4 Le système permet d’indiquer le rayon d’un produit (D-02).
- EF-01.5 Le système permet d’indiquer le prix unitaire d’un produit (D-02).
- EF-01.6 Le système permet à l’intendante de créer une recette en indiquant son nom (D-01).
- EF-01.7 Le système permet d’ajouter à une recette un produit avec la quantité nécessaire pour une personne (RM-01, D-01).
- EF-01.8 Le système permet de modifier une recette existante (D-01).
- EF-01.9 Le système permet de modifier un produit existant (D-02).
- EF-01.10 Le système fournit un modèle de saisie qui indique les informations à encoder pour une recette (D-01).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-01.1 | L’intendante crée le produit « Spaghetti » avec l’unité « kg ». | Le produit apparaît dans la liste des produits avec son unité. |
| EF-01.2 | Elle tente d’enregistrer un produit sans indiquer s’il est frais ou sec. | L’enregistrement est refusé et le système lui demande de choisir frais ou sec. |
| EF-01.3 | Elle indique « grossiste » comme magasin du produit « Spaghetti ». | La fiche du produit affiche « grossiste ». |
| EF-01.4 | Elle indique le rayon « Pâtes et riz » pour « Spaghetti ». | La fiche du produit affiche ce rayon. |
| EF-01.5 | Elle indique le prix de 1,80 € par kg pour « Spaghetti » (valeur fictive). | La fiche du produit affiche 1,80 € par kg. |
| EF-01.6 | Elle crée la recette « Spaghetti bolognaise ». | La recette apparaît dans la liste des recettes. |
| EF-01.7 | Elle ajoute 0,1 kg de « Spaghetti » à la recette. | La recette affiche 0,1 kg de spaghetti par personne. |
| EF-01.8 | Elle remplace 0,1 kg par 0,12 kg dans la recette. | La recette affiche 0,12 kg et les calculs suivants utilisent cette valeur. |
| EF-01.9 | Elle remplace le prix de « Spaghetti » par 1,90 € par kg. | La fiche affiche le nouveau prix et les estimations de coût suivantes l’utilisent. |
| EF-01.10 | Elle ouvre le modèle de saisie d’une recette. | Le modèle indique les informations à encoder : nom, produits, quantité par personne et unité. |

#### Données impliquées

- crée et modifie des recettes (D-01) ;
- crée et modifie des produits (D-02).

### F-02 — Composer les menus

**Acteur(s) :** intendante

**Priorité :** indispensable

#### Description

L’intendante compose le menu des douze jours du camp : pour chaque repas, elle choisit la ou les recettes servies. Ce menu est la base de tous les calculs de quantités, d’achats et de coûts.

#### Exigences

- EF-02.1 Le système permet d’associer une recette à un repas d’un jour du camp (D-01, D-04).
- EF-02.2 Le système permet de composer un menu pour chacun des 12 jours du camp (D-04).
- EF-02.3 Le système permet de remplacer la recette associée à un repas (D-04).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-02.1 | L’intendante associe la recette « Spaghetti bolognaise » au souper du jour 3. | Le menu du jour 3 affiche cette recette au souper. |
| EF-02.2 | Elle ouvre le menu du camp. | Les jours 1 à 12 sont disponibles, et aucun treizième jour n’existe. |
| EF-02.3 | Elle remplace la recette du souper du jour 3 par « Gratin de légumes ». | Le menu du jour 3 affiche « Gratin de légumes » au souper et n’affiche plus l’ancienne recette. |

#### Données impliquées

- consulte les recettes (D-01) ;
- crée et modifie le menu (D-04).

### F-03 — Calculer les quantités à acheter

**Acteur(s) :** intendante

**Priorité :** indispensable

#### Description

À partir des menus, des recettes et des effectifs par tranche d’âge, le système calcule la quantité totale de chaque produit à acheter pour les douze jours. Les jeunes ne mangeant pas comme les adultes, le calcul tient compte de l’âge selon la règle RM-02.

#### Exigences

- EF-03.1 Le système permet à l’intendante d’indiquer le nombre de personnes de chaque tranche d’âge (D-03).
- EF-03.2 Le système calcule le nombre de portions d’un repas en additionnant, pour chaque tranche d’âge, le nombre de personnes multiplié par le coefficient de portion (RM-02).
- EF-03.3 Le système calcule la quantité de chaque produit nécessaire à un repas en multipliant la quantité par personne de la recette (RM-01) par le nombre de portions du repas.
- EF-03.4 Le système additionne, pour chaque produit, les quantités nécessaires à tous les repas du menu (D-04).
- EF-03.5 Le système recalcule les quantités lorsque les effectifs ou les menus sont modifiés.
- EF-03.6 Le système affiche, pour chaque produit, la quantité totale à acheter avec son unité (D-02).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-03.1 | L’intendante indique 15 jeunes de 12-13 ans, 20 jeunes de 14-16 ans et 9 adultes (valeurs fictives). | Le système affiche un total de 44 personnes. |
| EF-03.2 | Avec les effectifs ci-dessus. | Le nombre de portions est de 43 (15 × 0,8 + 20 × 1,1 + 9 × 1). |
| EF-03.3 | Un souper de 43 portions comprend la recette « Spaghetti bolognaise » (0,1 kg de spaghetti par personne). | La quantité de spaghetti nécessaire pour ce souper est de 4,3 kg. |
| EF-03.4 | Cette recette est servie à deux repas de 43 portions chacun. | Le système indique 8,6 kg de spaghetti pour l’ensemble de ces deux repas. |
| EF-03.5 | L’intendante modifie les effectifs : 14 jeunes de 12-13 ans, 21 jeunes de 14-16 ans, 9 adultes. | Le nombre de portions passe de 43 à 43,3 et la quantité de spaghetti d’un repas passe de 4,3 kg à 4,33 kg. |
| EF-03.6 | Le calcul est terminé pour un menu où les spaghetti ne sont servis qu’à ces deux repas. | Le système affiche une ligne par produit, par exemple « Spaghetti — 8,6 kg ». |

#### Données impliquées

- crée, modifie et consulte les effectifs (D-03) ;
- consulte les recettes (D-01), les produits (D-02) et le menu (D-04).

### F-04 — Planifier les achats

**Acteur(s) :** intendante

**Priorité :** indispensable

#### Description

À partir du menu, le système indique à quelle date acheter chaque produit : les produits frais au plus deux jours avant leur service, et la veille en cas de forte chaleur annoncée ; les produits du grossiste dans une commande à passer deux semaines avant le camp. Cette fonctionnalité vise directement la perte de produits frais de l’an dernier.

#### Exigences

- EF-04.1 Le système permet d’indiquer la date de début du camp (D-04).
- EF-04.2 Le système prévoit une course de frais tous les deux jours pendant le camp (RM-08).
- EF-04.3 Le système affecte chaque produit frais à une course située au plus deux jours avant le repas où il est servi (RM-03, RM-04).
- EF-04.4 Le système permet d’indiquer qu’une température supérieure à 30 °C est annoncée pour un jour du camp (RM-05, D-04).
- EF-04.5 Pour un repas servi un jour de forte chaleur annoncée, le système affecte les produits frais de ce repas à une course située la veille du repas (RM-05).
- EF-04.6 Lorsqu’aucune course n’est prévue la veille d’un tel repas, le système ajoute une course de frais ce jour-là (RM-05).
- EF-04.7 Le système affecte à la commande au grossiste les produits dont le magasin d’achat est le grossiste (RM-06, RM-07).
- EF-04.8 Le système affiche la date de commande au grossiste, fixée à 14 jours avant le début du camp (RM-07).

#### Critères d’acceptation

Les exemples ci-dessous supposent des courses de frais aux jours 1, 3, 5, 7, 9 et 11 (jours exacts à confirmer, voir Q-03).

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-04.1 | L’intendante indique le 3 juillet comme début du camp (date fictive). | Le jour 1 est le 3 juillet et le jour 12 est le 14 juillet. |
| EF-04.2 | Le camp dure 12 jours. | Le plan comporte six courses de frais espacées de deux jours (par exemple aux jours 1, 3, 5, 7, 9 et 11). |
| EF-04.3 | Le souper du jour 6 contient du poulet, produit frais. | Le poulet est affecté à la course du jour 5, et non à celle du jour 3 (trois jours avant le repas). |
| EF-04.4 | L’intendante indique qu’une température supérieure à 30 °C est annoncée pour le jour 5. | Le jour 5 est affiché avec l’indicateur de forte chaleur. |
| EF-04.5 | Le souper du jour 5 contient du poulet et le jour 5 est marqué comme chaud. | Le poulet est affecté à une course du jour 4 (la veille). |
| EF-04.6 | Dans la même situation, aucune course n’est prévue le jour 4. | Le plan comprend une course supplémentaire au jour 4. |
| EF-04.7 | Le produit « Riz » a pour magasin le grossiste. | Le riz figure dans la commande au grossiste et dans aucune course de frais. |
| EF-04.8 | Le camp commence le 3 juillet (date fictive). | La date de commande au grossiste affichée est le 19 juin. |

#### Données impliquées

- consulte et modifie le menu (D-04) : date de début du camp et indicateur de forte chaleur ;
- consulte les produits (D-02) : type frais ou sec, magasin d’achat.

### F-05 — Générer les listes de courses

**Acteur(s) :** intendante

**Priorité :** souhaitable

#### Description

Le système présente le plan d’achats sous forme de listes de courses prêtes à l’emploi, triées par magasin et par rayon. L’intendante n’a plus à les recopier ni à les trier à la main, ce qui lui prend beaucoup de temps aujourd’hui.

#### Exigences

- EF-05.1 Le système génère, pour chaque course et pour la commande au grossiste, la liste des produits à acheter avec leurs quantités (EF-03.4, EF-04.3, EF-04.7).
- EF-05.2 Le système présente chaque liste par magasin (D-02).
- EF-05.3 Le système classe les produits de chaque liste par rayon (D-02).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-05.1 | Le plan prévoit une course au jour 5. | Le système affiche, pour cette course, la liste des produits à acheter avec leurs quantités. |
| EF-05.2 | L’intendante consulte la liste de la course du jour 5 et celle de la commande au grossiste. | Chaque liste indique le nom de son magasin et ne contient que des produits de ce magasin. |
| EF-05.3 | La liste du jour 5 contient « Poulet » (rayon boucherie) et « Yaourts » (rayon produits laitiers). | Les produits sont regroupés par rayon : « Poulet » apparaît sous son rayon et « Yaourts » sous le sien. |

#### Données impliquées

- consulte les produits (D-02) : magasin et rayon ;
- consulte le menu (D-04).

### F-06 — Estimer le coût et suivre le budget

**Acteur(s) :** intendante

**Priorité :** indispensable

#### Description

Le système estime le coût des achats à partir des quantités et des prix, puis le compare au budget du camp. L’intendante encode ensuite ses tickets de caisse : le système tient alors un simple compteur du total dépensé et du budget restant, ce qui lui permet de savoir si elle peut se permettre un extra ou si elle doit se restreindre.

#### Exigences

- EF-06.1 Le système calcule le coût estimé de chaque produit en multipliant sa quantité totale à acheter (EF-03.4) par son prix unitaire (D-02).
- EF-06.2 Le système calcule le coût estimé total des achats du camp, somme des coûts estimés de tous les produits.
- EF-06.3 Le système calcule le budget du camp à raison de 6,50 € par personne et par jour (RM-09, D-07).
- EF-06.4 Le système affiche la différence entre le coût estimé total et le budget du camp (RM-09).
- EF-06.5 Le système permet à l’intendante d’encoder un ticket de caisse en indiquant sa date, son magasin et son montant (D-05).
- EF-06.6 Le système affiche le total dépensé, égal à la somme des montants des tickets encodés (D-05, D-07).
- EF-06.7 Le système affiche le budget restant, égal au budget du camp moins le total dépensé (RM-09, D-07).
- EF-06.8 Le système permet de corriger un ticket déjà encodé (D-05).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-06.1 | 4,3 kg de « Spaghetti » à acheter, au prix de 1,80 € par kg (valeurs fictives). | Le coût estimé du produit est de 7,74 €. |
| EF-06.2 | Le menu ne contient que ces spaghetti (7,74 €) et 6,45 kg de tomates à 2,00 € par kg (12,90 €). | Le coût estimé total est de 20,64 €. |
| EF-06.3 | Les effectifs totalisent 44 personnes et le camp dure 12 jours. | Le budget du camp est de 3 432 €. |
| EF-06.4 | Le coût estimé total est de 3 500 € et le budget de 3 432 €. | Le système indique un dépassement de 68 €. |
| EF-06.5 | L’intendante encode un ticket du supermarché daté du jour 3, d’un montant de 126,40 € (valeurs fictives). | Le ticket apparaît dans la liste avec sa date, son magasin et son montant. |
| EF-06.6 | Deux tickets sont encodés : 126,40 € et 98,60 €. | Le total dépensé est de 225,00 €. |
| EF-06.7 | Le budget est de 3 432 € et le total dépensé de 225,00 €. | Le budget restant est de 3 207,00 €. |
| EF-06.8 | L’intendante corrige le ticket de 98,60 € en 89,60 €. | Le total dépensé est de 216,00 € et le budget restant de 3 216,00 €. |

#### Données impliquées

- consulte les produits (D-02) : prix unitaire ;
- consulte les effectifs (D-03) ;
- crée, corrige et consulte les tickets de caisse (D-05) ;
- consulte le budget du camp (D-07).

### F-07 — Consulter le stock restant

**Acteur(s) :** intendante

**Priorité :** souhaitable

#### Description

À mi-camp, l’intendante compte ce qu’il reste dans la tente d’intendance et l’encode. Elle peut ensuite voir d’un coup d’œil la quantité restante d’un produit, sans chercher dans des tableaux, pour décider s’il faut en racheter (par exemple du riz ou des pâtes). Le système ne calcule pas le stock lui-même : la cliente préfère compter elle-même.

#### Exigences

- EF-07.1 Le système permet à l’intendante d’encoder la quantité restante d’un produit (D-06).
- EF-07.2 Le système affiche la quantité restante d’un produit avec son unité (D-06).

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
| --- | --- | --- |
| EF-07.1 | Au jour 6, l’intendante encode 3 kg de « Riz » restants. | Le stock du riz est enregistré à 3 kg, avec la date du comptage. |
| EF-07.2 | Elle consulte le produit « Riz ». | Le système affiche « 3 kg ». |

#### Données impliquées

- crée, modifie et consulte le stock restant (D-06) ;
- consulte les produits (D-02).

## 3.2. Exigences non fonctionnelles

Les valeurs marquées (proposé) n’ont pas été données par la cliente : elles doivent être validées avec elle (Q-15).

| ID | Exigence | Vérification |
| --- | --- | --- |
| ENF-01 | Toutes les fonctionnalités F-01 à F-07 sont utilisables sans connexion internet. | Test de chaque fonctionnalité avec la connexion internet désactivée. |
| ENF-02 | Le système est utilisable sur l’ordinateur portable de l’intendante. | Test lors de la recette, sur son ordinateur portable (système à préciser, Q-10). |
| ENF-03 (proposé) | La quantité restante d’un produit s’affiche en au plus trois actions (clics ou saisies) depuis l’écran d’accueil. | Comptage des actions nécessaires pour consulter cinq produits différents. |
| ENF-04 (proposé) | Le calcul des quantités à acheter pour un menu complet de 12 jours s’affiche en moins de 5 secondes. | Mesure du temps de calcul sur un menu complet de 12 jours, sur l’ordinateur portable de l’intendante. |
| ENF-05 | Les données encodées ne sont pas perdues lorsque l’ordinateur s’éteint brusquement (batterie vide, coupure de courant). | Encoder une recette, éteindre brutalement le programme ou l’ordinateur, puis rouvrir l’outil et vérifier que la recette est présente. |
| ENF-06 | L’interface est entièrement en français. | Relecture de tous les écrans lors de la recette. |

# 4. Contraintes

- **Réseau :** pas de connexion internet fiable au camp (connexion très lente) ; l’outil ne peut pas en dépendre (ENF-01).
- **Énergie :** pas de prise électrique fiable au camp ; seule une batterie externe pour les téléphones est disponible.
- **Matériel :** ordinateur portable de l’intendante (système d’exploitation à préciser, Q-10) ; usage occasionnel possible sur téléphone s’il est chargé.
- **Technologie :** aucune technologie (langage, base de données) n’est imposée par la cliente.
- **Délai :** l’outil doit être utilisable au moins trois semaines avant le début du camp (début juillet), soit début juin, car la commande au grossiste doit être passée à la mi-juin (RM-07).
- **Utilisatrice :** l’intendante n’est pas développeuse ; toute procédure (utilisation, dépannage) doit être expliquée simplement.
- **Conservation des produits frais :** une seule glacière d’environ 80 litres est disponible au camp (Q-02).

# 5. Budget

Le budget du projet (en euros ou en heures de travail) n’a pas été précisé par la cliente (Q-12). Il ne faut pas le confondre avec le budget du camp (RM-09), qui concerne la nourriture.

# 6. Livrables et planning

## 6.1. Livrables

- l’outil, en deux versions : le MVP (F-01, F-02, F-03 et F-06), puis la version complète (F-01 à F-07) ;
- le modèle de saisie d’une recette (EF-01.10) ;
- une documentation d’utilisation simple, avec la marche à suivre en cas de problème ;
- le code source (à confirmer selon les consignes du cours).

## 6.2. Échéances

| Étape | Échéance | Origine |
| --- | --- | --- |
| Version de test (MVP : F-01, F-02, F-03, F-06) | À fixer avec la cliente, avant la version complète | Proposition de l’équipe |
| Version complète utilisable | Au moins 3 semaines avant le début du camp, soit début juin | Cliente |
| Commande du sec au grossiste | 14 jours avant le début du camp, soit mi-juin | Cliente (RM-07) |
| Début du camp | Début juillet | Cliente |

Les jalons détaillés du développement seront fixés après la validation du cahier des charges.

## 6.3. Retours vers le client

- Démonstration du MVP à Mme Delhaye, qui compare les quantités et les coûts calculés avec ses calculs de l’an dernier.
- Démonstration de la version complète avant la date limite d’utilisation (début juin).
- Entre les démonstrations, échanges écrits pour recueillir ses remarques.
- Les dates exactes restent à fixer avec la cliente.

# 7. Validation du projet

- **Qui valide :** Mme Delhaye, intendante, avec l’accord du chef de troupe si nécessaire (Q-12).
- **Quand :** à la livraison du MVP, puis à la livraison de la version complète (au moins trois semaines avant le camp).
- **Sur quelle base :** les critères d’acceptation de la section 3.1 et les vérifications de la section 3.2.
- **Suivi des anomalies (proposé) :** l’intendante signale l’anomalie à l’équipe par écrit, en décrivant ce qu’elle a fait et ce qu’elle a obtenu. L’équipe l’enregistre comme issue GitHub en citant l’identifiant de l’exigence concernée (par exemple EF-03.2), puis informe la cliente de son traitement.

# 8. Maintenance

La cliente n’est pas développeuse et ne veut pas rester bloquée en plein camp si l’outil tombe en panne : elle attend soit des consignes claires pour se dépanner, soit qu’une autre personne prenne la correction en charge. Reste à définir avec elle (Q-11) qui corrige les anomalies après la livraison, pendant combien de temps, comment une évolution est demandée et comment elle est facturée. En attendant, la documentation d’utilisation (6.1) comprend la marche à suivre en cas de problème.

# 9. Questions ouvertes

| ID | Question | À qui | Parties impactées |
| --- | --- | --- | --- |
| Q-01 | Quels sont les effectifs exacts par tranche d’âge ? Que se passe-t-il pour un jeune de 17 ans ou de moins de 12 ans, absents des tranches de RM-02 ? | Mme Delhaye (liste annoncée pour après le week-end) | RM-02, D-03, F-03 |
| Q-02 | Quelle est la capacité exacte de la glacière (environ 80 litres) ? L’outil doit-il en tenir compte pour limiter les quantités de frais achetées par course ? | Mme Delhaye | F-04, section 4 |
| Q-03 | À quels jours exacts ont lieu les courses de frais (première course avant ou pendant le camp) ? | Mme Delhaye | RM-08, EF-04.2 |
| Q-04 | Pour la forte chaleur, quelle prévision déclenche l’achat la veille (celle du jour du repas ou du jour d’achat) ? L’intendante indiquera-t-elle elle-même les jours concernés dans l’outil ? | Mme Delhaye | RM-05, EF-04.4 à EF-04.6 |
| Q-05 | Quels sont les repas servis chaque jour (petit-déjeuner, repas de midi, goûter, souper) ? Un repas peut-il comporter plusieurs recettes ? | Mme Delhaye | D-04, F-02 |
| Q-06 | Combien de produits différents l’outil doit-il gérer environ ? | Mme Delhaye | D-02, F-01 |
| Q-07 | Comment l’intendante connaît-elle les prix unitaires (tickets de caisse ou de mémoire) et comment les met-elle à jour ? | Mme Delhaye | D-02, EF-01.5, F-06 |
| Q-08 | Faut-il encoder uniquement le montant total d’un ticket, ou chaque ligne du ticket ? | Mme Delhaye | D-05, EF-06.5, F-06 |
| Q-09 | Le budget du camp est-il calculé par le système (effectifs et jours) ou saisi par l’intendante ? | Mme Delhaye | D-07, EF-06.3 |
| Q-10 | Quel est le système d’exploitation de l’ordinateur portable de l’intendante ? | Mme Delhaye | ENF-02, section 4 |
| Q-11 | Qui corrige les anomalies après la livraison (y compris pendant le camp), pendant combien de temps et selon quelles modalités ? | Mme Delhaye, chef de troupe et équipe | Section 8 |
| Q-12 | Quel est le budget du projet ? Quel est le rôle exact du chef de troupe dans la validation, et dans quels cas intervient-il ? | Mme Delhaye et chef de troupe | Sections 1.2, 5 et 7 |
| Q-13 | Les recettes, produits, menus, tickets et budgets sont-ils conservés d’une année à l’autre, et combien de temps ? | Mme Delhaye | D-01, D-02, D-04, D-05, D-07 |
| Q-14 | Certains produits secs (par exemple les biscuits et le chocolat du goûter) sont-ils achetés au supermarché ? Où se fait un réassort de sec à mi-camp ? | Mme Delhaye | RM-03, RM-06, EF-04.7 |
| Q-15 | Les valeurs proposées (ENF-03, ENF-04 et les cibles des objectifs O-02, O-03 et O-04) conviennent-elles ? | Mme Delhaye | Sections 1.3 et 3.2 |
| Q-16 | D’autres personnes (animateurs, chef de troupe) utiliseront-elles l’outil ? | Mme Delhaye | Section 2.2 |

# 10. Glossaire

| Terme | Définition |
| --- | --- |
| Animateur | Adulte qui encadre les éclaireurs pendant le camp. |
| Chef de troupe | Responsable de la troupe ; peut donner son accord sur la validation du projet. |
| Commande au grossiste | Achat des produits secs, à passer deux semaines avant le camp (RM-07). |
| Course de frais | Achat de produits frais au supermarché, tous les deux jours pendant le camp (RM-08). |
| Critère d’acceptation | Situation concrète permettant de vérifier qu’une exigence est satisfaite. |
| Éclaireur | Jeune membre de la troupe qui participe au camp. |
| Exigence | Condition précise et vérifiable que l’outil doit satisfaire. |
| Glacière | Seul moyen de conservation au froid au camp : une grande glacière de camping d’environ 80 litres, avec des pains de glace remplacés tous les deux jours. |
| Grossiste | Magasin où l’intendante achète le sec : moins cher, mais avec une commande à passer à l’avance. |
| Intendante | Personne chargée des menus, des quantités et des courses du camp. |
| Menu | Ensemble des repas prévus pour les douze jours du camp. |
| MVP (Minimum Viable Product) | Première version simple de l’outil, destinée à être testée rapidement. |
| Portion | Quantité d’une recette pour une personne adulte ; les jeunes comptent pour 0,8 ou 1,1 portion (RM-02). |
| Produit frais | Produit à acheter au plus deux jours avant son service (RM-03, RM-04). |
| Produit sec | Produit qui n’est pas frais, acheté en règle générale chez le grossiste (RM-06). |
| Rayon | Zone d’un magasin où se trouve un produit. |
| Recette (cuisine) | Plat décrit par ses produits et leurs quantités pour une personne (RM-01). |
| Recette (validation) | Phase de test où la cliente vérifie que l’outil respecte les exigences et les critères d’acceptation. |
| Tente d’intendance | Tente où est conservé le stock de nourriture du camp. |
| Ticket de caisse | Justificatif d’un achat, encodé par l’intendante pour suivre le budget. |
| Troupe des Hérons | Troupe scoute cliente du projet. |

# Annexes

## Annexe A - Synthèse des échanges avec la cliente

| Sujet | Ce que la cliente a dit |
| --- | --- |
| Camp et effectifs | 44 personnes sous tente pendant 12 jours en juillet : 35 éclaireurs, 8 animateurs et elle-même, tous adultes sauf les éclaireurs ; liste des âges promise. |
| Outils actuels | Un cahier à spirale (environ 40 recettes pour une personne) et un fichier Excel « bricolé ». |
| Portions | 0,8 pour les 12-13 ans, 1 pour les adultes, 1,1 pour les 14-16 ans ; « mange comme deux » était une façon de parler. |
| Produits frais | Viande, lait, yaourts, beurre, œufs, légumes, fruits et pain ; achetés au plus deux jours avant, la veille dès que plus de 30 °C sont annoncés ; une course de frais tous les deux jours (six en tout) ; une glacière d’environ 80 litres. |
| Produits secs | Achetés chez le grossiste, moins cher, avec commande deux semaines à l’avance (mi-juin). |
| Budget | 6,50 € par personne et par jour, tout compris, soit 3 432 € ; dépassement de 400 € l’an dernier. |
| Problèmes | Viande achetée trois jours avant par forte chaleur et en partie jetée ; achats de dernière minute (pain, lait, fruits, goûters) ; au moins deux semaines à temps plein de préparation. |
| Attentes | Calculer ce qu’il faut acheter, quand et combien ça coûte ; voir le total dépensé et le budget restant ; listes de courses triées par magasin et par rayon ; consulter le stock à mi-camp, qu’elle compte et encode elle-même. |
| Utilisation | Surtout elle seule, sur ordinateur portable, sans compter sur internet ; outil simple et rapide à consulter. |
| Périmètre | Elle encode elle-même ses recettes ; hors périmètre : inscriptions et comptabilité de l’unité ; résumé du périmètre validé par elle. |
| Planning et validation | Outil prêt au moins trois semaines avant le camp ; première version de test acceptée si elle calcule quantités et budget ; validation par l’intendante, avec l’accord du chef de troupe si besoin ; elle n’est pas développeuse. |

## Annexe B - Transcript complet des échanges

[Échange complet avec la cliente](https://oui.ephec.be/s/f63b434e-a23e-4215-b233-180526db03a9)
