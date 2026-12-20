# Maths en étoiles

Jeu de calcul pour le CE2, utilisable sans connexion. C'est la version web de [MathChildGame](https://github.com/paulazuelos/MathChildGame).

**Jouer :** https://paulazuelos.github.io/maths-etoiles/

## Installer sur un téléphone Android

1. Ouvrir l'adresse ci-dessus dans Chrome.
2. Appuyer sur « Installer l'appli sur ce téléphone » dans l'appli, ou passer par le menu ⋮ puis « Installer l'application ».
3. L'icône de la chouette apparaît sur l'écran d'accueil. L'appli marche ensuite sans connexion internet.

## Contenu

Treize types d'exercices, chacun avec ses propres niveaux :

| Famille | Exercice | Niveaux |
|---|---|---|
| Calcul | Addition | Unités, retenue, dizaines, centaines (avec et sans retenue) |
| Calcul | Soustraction | Unités, retenue, dizaines, centaines (avec et sans retenue) |
| Calcul | Multiplication | Tables de 2, 5 et 10 jusqu'à 2 à 9, puis grand nombre × chiffre |
| Calcul | Division | Partage, tables, problèmes de partage, paquets complets, reste |
| Calcul | Compléments | À 10, à 20, à la dizaine, à 100, à 1 000 |
| Calcul | Doubles et moitiés | Jusqu'à 10, 20, 50, 100, centaines |
| Calcul | × 10, × 100 | × 10, × 100, × 1 000, ÷ 10 et ÷ 100 |
| Nombres | Numération | Dizaines/unités, centaines, chiffre des…, nombres en lettres, milliers |
| Nombres | Suites logiques | De 1, 2, 5, 10, 25, 50, 100 en plus ou en moins, nombre manquant |
| Nombres | Arrondir | À la dizaine, à la centaine, au millier, encadrement |
| Mesures | Euros | Euros entiers, dizaines de centimes, centimes, jusqu'à 100 € |
| Mesures | Mesures | m/cm, kg/g, L/cL, km/m, mesures mélangées |
| Problèmes | Problèmes | 27 énoncés en 6 niveaux : informations inutiles, problèmes à l'envers, moitié, tiers, quart |

Les problèmes utilisent les prénoms saisis dans les réglages (copains, famille).

On gagne 1 étoile par bonne réponse, avec des bonus pour les séries et les sans-faute, ainsi que 17 trophées à débloquer. On passe au niveau suivant avec 8 bonnes réponses sur 10 (modifiable dans les réglages).

La progression est enregistrée dans le navigateur du téléphone (localStorage).

## Aussi dans l'appli

- **Nouveaux exercices** : Comparer (<, =, >), Ranger des nombres, Lire l'heure (horloge), Durées, Rendre la monnaie (pièces et billets), Calendrier.
- **Quiz du jour** : 5 questions surprises par jour, avec une série de jours consécutifs.
- **Mes défis du jour** : 3 calculs proposés chaque jour (le moins réussi, le moins joué, un calcul à découvrir) ; étoiles doublées, et 10 étoiles bonus plus un trophée quand les 3 sont relevés.
- **Changer d'exercice** : après N séries d'affilée du même calcul ou du même jeu (réglable), l'appli propose un autre calcul ; en mode strict, l'exercice se repose jusqu'à ce qu'un autre soit joué.
- **Exercices et jeux désactivables** par les parents dans les réglages.
- **Jeux** : Contre la montre, Mémory des tables, Pyramide, Carré magique, Le compte est bon.
- **Habille ta chouette** : 8 accessoires débloqués avec les étoiles.
- **Bilan pour les parents** (page Progrès) : notions à retravailler, notions maîtrisées, dernières erreurs.

## Fichiers

- `index.html` : toute l'appli (HTML, CSS et JavaScript, sans dépendance)
- `sw.js` : mise en mémoire pour le mode hors ligne. **Changer `VERSION` à chaque modification** pour que les téléphones reçoivent la mise à jour.
- `manifest.webmanifest` et `icons/` : installation sur l'écran d'accueil
- `fonts/` : polices Fredoka et Nunito (licence SIL Open Font License)
