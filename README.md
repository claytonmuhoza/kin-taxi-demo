# Taxi Kin

Un petit jeu de taxi en 3D dans une Kinshasa simplifiée. On prend des clients, on négocie le prix et on les dépose avant la nuit, en respectant le code de la route.

**[Jouer en ligne](https://claytonmuhoza.github.io/kin-taxi-demo/)**

![Le taxi sur le Bd du 30 Juin](capture.png)

> Prototype : le plan de la ville est une grille inspirée de Kinshasa, pas le vrai tracé des rues. Les clients et les tarifs sont inventés.

## Le jeu

- **Clients** : arrête-toi dans un cercle jaune, accepte, négocie ou refuse la course, puis suis les flèches bleues jusqu'à la destination.
- **Pourboire** : il dépend de ta conduite et de ta rapidité.
- **Circulation** : taxis jaunes, minibus, voitures et motos wewa respectent les feux. Trois carrefours ont un robot de circulation.
- **Journée** : 7 minutes de jeu, du matin à la nuit, avec un bilan à la fin.
- **Carte 3D** : toute la ville vue d'en haut, avec ses lieux connus (Marché central, Stade des Martyrs, Palais du Peuple, Échangeur de Limete, etc.).

## Commandes

| Action | Clavier AZERTY | Clavier QWERTY |
|---|---|---|
| Conduire | Flèches ou `Z` `Q` `S` `D` | Flèches ou `W` `A` `S` `D` |
| Frein à main | `Espace` | `Espace` |
| Clignotant gauche, droit | `A`, `E` | `Q`, `E` |
| Accepter la course | `Entrée` | `Entrée` |
| Négocier | `N` | `N` |
| Refuser la course | `Échap` | `Échap` |
| Carte 3D | `M` | `M` |
| Changer de caméra | `C` | `C` |
| Klaxon | `H` | `H` |
| Pause | `P` | `P` |

Sur téléphone et tablette, les boutons s'affichent à l'écran.

## Code de la route

Le permis commence avec 12 points. À 0, il est suspendu et la journée s'arrête. Une course sans faute rend 1 point.

| Infraction | Amende | Points |
|---|---|---|
| Feu rouge grillé | 10 000 FC | 3 |
| Contresens | 8 000 FC | 2 |
| Accrochage | 7 000 FC | 2 |
| Excès de vitesse | 5 000 FC | 1 |
| Conduite sur le trottoir | 5 000 FC | 1 |
| Clignotant oublié | 1 000 FC | 0 |

La vitesse est limitée à 60 km/h sur les boulevards et à 50 km/h sur les avenues.

## Lancer le jeu sur son ordinateur

Il n'y a rien à installer ni à compiler. Ouvre `index.html` dans un navigateur récent, avec une connexion internet pour charger Three.js et les polices.

Avec un serveur local :

```bash
python3 -m http.server 8000
```

Puis ouvre <http://localhost:8000>.

## Mettre en ligne avec GitHub Pages

1. Dépose `index.html`, `README.md` et `capture.png` à la racine du dépôt, sur la branche `main`.
2. Ouvre **Settings**, puis **Pages**.
3. Dans **Source**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.
4. Enregistre. Le lien du jeu apparaît sur cette page après la mise en ligne.

## Technique

- Un seul fichier, `index.html` : HTML, CSS et JavaScript, sans étape de build.
- Rendu 3D avec [Three.js](https://threejs.org/) 0.160, chargé depuis jsDelivr.
- Ville, bâtiments et véhicules générés par le code, sans modèle 3D externe.
- Sons produits avec la Web Audio API.
- Polices Lilita One et Figtree, depuis Google Fonts.
- Meilleure recette enregistrée dans le navigateur (`localStorage`).

## Limites actuelles

- Les rues ne suivent pas le vrai plan et les distances sont raccourcies.
- Les piétons restent sur les trottoirs et ne traversent pas.
- Aucune voiture de police ne circule : les amendes sont automatiques.
- La fluidité n'a pas encore été mesurée sur téléphone.

## Idées pour la suite

- [ ] Importer les vraies rues d'un quartier, comme Gombe, depuis OpenStreetMap
- [ ] Faire traverser les piétons aux passages protégés
- [ ] Ajouter des voitures de police
- [ ] Ajouter des missions et des améliorations pour le taxi
