# Maths en étoiles

Jeu de calcul pour le CE2, utilisable sans connexion. C'est la version web de [MathChildGame](https://github.com/paulazuelos/MathChildGame).

**Jouer :** https://paulazuelos.github.io/maths-etoiles/

## Installer sur un téléphone Android

1. Ouvrir l'adresse ci-dessus dans Chrome.
2. Appuyer sur « Installer l'appli sur ce téléphone » dans l'appli, ou passer par le menu ⋮ puis « Installer l'application ».
3. L'icône de la chouette apparaît sur l'écran d'accueil. L'appli marche ensuite sans connexion internet.

## Contenu

Six types d'exercices, chacun avec ses propres niveaux :

| Exercice | Niveaux |
|---|---|
| Addition | Unités, retenue, dizaines, centaines (avec et sans retenue) |
| Soustraction | Unités, retenue, dizaines, centaines (avec et sans retenue) |
| Multiplication | Tables de 2, 5 et 10 jusqu'à 2 à 9, puis grand nombre × chiffre |
| Numération | Dizaines/unités, centaines, chiffre des…, nombres en lettres, milliers |
| Euros | Euros entiers, dizaines de centimes, centimes, jusqu'à 100 € |
| Problèmes | 15 énoncés en 5 niveaux |

On gagne 1 étoile par bonne réponse, avec des bonus pour les séries et les sans-faute, ainsi que 17 trophées à débloquer. On passe au niveau suivant avec 8 bonnes réponses sur 10 (modifiable dans les réglages).

La progression est enregistrée dans le navigateur du téléphone (localStorage).

## Fichiers

- `index.html` : toute l'appli (HTML, CSS et JavaScript, sans dépendance)
- `sw.js` : mise en mémoire pour le mode hors ligne. **Changer `VERSION` à chaque modification** pour que les téléphones reçoivent la mise à jour.
- `manifest.webmanifest` et `icons/` : installation sur l'écran d'accueil
- `fonts/` : polices Fredoka et Nunito (licence SIL Open Font License)
