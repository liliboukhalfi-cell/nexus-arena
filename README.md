# ⚔ Zone Hostile — Shooter FPS

Jeu de tir 3D à la première personne : survis à des vagues d'ennemis, seul ou en
multijoueur. Personnages anime (VRM), 4 armes, progression par niveaux.

Tout tient dans **un seul fichier** : `index.html` (rien à installer, rien à compiler).

## ▶ Jouer sur ce PC

Double-clique sur **`Jouer.bat`** → le jeu s'ouvre sur `http://localhost:5174`.

## 👥 Jouer à deux sur le même Wi-Fi

Double-clique sur **`Jouer-avec-un-pote.bat`** :
1. La première fois, autorise le pare-feu (fenêtre bleue → **Oui**).
2. Une fenêtre affiche une adresse verte `http://192.168.x.x:5174`.
3. Donne cette adresse à ton pote (même Wi-Fi) — il l'ouvre dans son navigateur.
4. Toi : **Créer une partie privée** → partage le code. Lui : **Rejoindre**.
5. Garde la fenêtre noire ouverte pendant la partie.

## 🎮 Contrôles

| Action | Clavier/souris | Tactile |
|--------|----------------|---------|
| Se déplacer | ZQSD / WASD | Joystick gauche |
| Viser | Souris | Glisser l'écran |
| Tirer | Clic gauche | Bouton 🔥 |
| Changer d'arme | Touches 1-4 ou molette | — |
| Recharger | R | Bouton R |
| Sauter | Espace | Bouton ⤴ |
| Construire un mur | B | Bouton 🧱 |
| Ouvrir une porte / conduire une voiture | E | Bouton 🚪 / 🚗 (apparaît à côté) |
| Vue 1ʳᵉ / 3ᵉ personne | V | — |
| Plein écran | F (à l'accueil) | Bouton ⛶ |

## 🏙 La carte (différente à chaque partie)

À chaque partie (Survival, Duel, Loup, salons), une **ville est générée au hasard** à partir d'une graine envoyée à tous les joueurs :
maisons, immeubles à étages, magasins, entrepôts avec mezzanine, tours à escalier en spirale, bunkers, ruines, parkings,
stations-service, cours de conteneurs, postes de guet… Cinq ambiances (centre-ville, banlieue, zone industrielle, base militaire, ruines).
On peut **entrer dans les bâtiments, monter par les escaliers jusqu'aux toits**, et **tirer par les fenêtres** (les fenêtres bloquent le
passage mais pas les balles). Seul le mode Extinction garde son labyrinthe.

**Construire** : touche **B** (ou bouton 🧱) pose un mur devant toi (5 max par personne, recharge 1,5 s). Les murs restent jusqu'à ce que
les balles les cassent. Autorisé en Survival et en Duel.

## 🌍 Monde vivant

- **Voitures** : approche-toi d'une voiture en état de marche et appuie sur **E** (ou 🚗). ZQSD / joystick pour conduire, E pour sortir.
  Elle écrase les monstres et **te protège** : c'est elle qui prend les coups (barre de vie 🚗 en haut de l'écran).
  À bout de forces elle fume, prend feu puis **explose** (tu es éjecté, dégâts autour, vitres soufflées).
- **Portes** qui s'ouvrent et se ferment (E / 🚪) ; les monstres savent les ouvrir.
- **Vitres cassables** : un tir les brise, et on peut ensuite sauter par la fenêtre. **Lampadaires cassables** pour plonger une rue dans le noir.
- **Butin** : soins 🩹 et munitions 📦 dans les bâtiments et en haut des tours (réapparaissent après 40 s).
- **Météo** tirée au sort avec la carte : nuit claire, pluie, brouillard, orage, plein jour, crépuscule.
- **Mini-carte** ronde : bâtiments, voitures, butin, monstres, coéquipiers.
- **Monstres** : ils suivent ta piste partout (escaliers, étages, toits), sautent les obstacles, ouvrent les portes et cassent tes murs.

## Contenu

- **8 personnages** anime (VRM/VRoid) sélectionnables à l'accueil, avec aperçu 3D tournable.
- **4 armes** : fusil d'assaut, pistolet, fusil à pompe, sniper (cadences, dégâts, dispersion différents).
- **Progression** : XP et niveaux sauvegardés entre les parties (meilleur score gardé).
- **Sons & musique** synthétisés (aucun fichier), désactivables dans ⚙ Paramètres.
- **Multijoueur P2P** (PeerJS) : en ligne public, partie privée par code, ou hors ligne contre des bots.
- **Qualité graphique** réglable (Basse/Normale/Haute) + baisse automatique si le jeu rame.

## Structure du dossier

```
shooter-game/
├── index.html              ← tout le jeu (HTML + CSS + JS)
├── Jouer.bat               ← lance le jeu en local
├── Jouer-avec-un-pote.bat  ← serveur réseau (même Wi-Fi)
├── serve.ps1               ← serveur local (localhost)
├── serve-lan.ps1           ← serveur réseau (toutes interfaces)
└── README.md
```

## Technos

- **Three.js** — rendu 3D
- **@pixiv/three-vrm** — personnages anime VRM
- **PeerJS** — multijoueur pair-à-pair (pas de serveur de jeu)
- **WebAudio** — sons et musique par synthèse

> Les librairies et modèles 3D sont chargés depuis des CDN : une connexion internet
> est nécessaire au premier lancement (ensuite mis en cache par le navigateur).
