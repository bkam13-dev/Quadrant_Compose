Quadrant Compose

Cette application divise l'écran du téléphone en 4 zones égales (quadrants), chacune ayant une couleur de fond différente et décrivant un composable de base d'Android : `Text`, `Image`, `Row` et `Column`.


  * Ce que fait cette application

L'écran est découpé exactement en 4 quarts (2 en haut, 2 en bas). Chaque quart contient :
1. Un titre en gras.
2. Une description expliquant le rôle de la fonction Compose.
3. Une couleur de fond distincte.
4. Un centrage parfait du texte verticalement et horizontalement.


  * Concepts

- `Row` & `Column` :
  - `Row` aligne les éléments côte à côte (horizontalement).
  - `Column` empile les éléments les uns sur les autres (verticalement).
- `Modifier.weight(1f)`:
  - Permet de diviser l'espace disponible de manière équitable. En donnant un poids de `1f` à chaque quadrant, Android sait qu'ils doivent tous occuper exactement 25% de l'écran.
- `Arrangement.Center` et `Alignment.CenterHorizontally` :
  - Placent les titres et descriptions au centre de chaque quadrant.
- Fonction réutilisable (`Quadrant`) :
  - Au lieu d'écrire 4 fois le même code pour chaque quadrant, on a créé une seule fonction qu'on appelle 4 fois avec des textes et couleurs différents.


  * Spécifications de l'Interface Utilisateur (UI)

  Couleurs utilisées (en hexadécimal)
- Quadrant Haut gauche (`Text composable`) : `Color(0xFFEADDFF)`
- Quadrant Haut droit** (`Image composable`) : `Color(0xFFD0BCFF)`
- Quadrant Bas gauche** (`Row composable`) : `Color(0xFFB69DF8)`
- Quadrant Bas droit** (`Column composable`) : `Color(0xFFF6EDFF)`

  * Marges et Styles
    
- Marge interne globale du quadrant (padding) : `16.dp` de chaque côté.
- Titre : Texte en Gras (`FontWeight.Bold`) avec un espace sous le titre (`padding(bottom = 16.dp)`).
- Description : Alignement du texte Justifié (`TextAlign.Justify`).

