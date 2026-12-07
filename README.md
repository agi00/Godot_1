# Chroniques du Donjon

RPG d'action 3D (Godot 4, GDScript) construit avec les packs KayKit et Stylized Nature du dossier `assets`.

## Lancer
Ouvrir le dossier avec `Godot_v4.7.2-stable_win64.exe` puis F5, ou en ligne de commande :
`Godot_v4.7.2-stable_win64.exe --path .`

## Commandes
| Action | Touche |
|---|---|
| Déplacement | ZQSD / flèches |
| Attaque | Clic gauche / Espace (vise vers la souris) |
| Interagir (PNJ, panneau, coffre, portail, entrée de la crypte) | E |
| Compétences actives | 1 (Tourbillon), 2 (Soin vital) |
| Inventaire / Compétences / Quêtes | I / K / J |
| Caméra | Clic droit + souris, PageUp/PageDown, molette (zoom) |
| Pause / sauvegarde | Échap |

## Contenu
- **4 classes** (Chevalier, Barbare, Mage, Voleur) avec aperçu 3D ; armes de mêlée, magie ou arbalète selon l'arme équipée.
- **Village** : relief généré, lacs et mares (shader d'eau avec écume), herbe, fleurs, arbres, rochers, feu de camp, étals, cabanes, cimetière et crypte.
- **Donjon aléatoire** : salles et couloirs différents à chaque entrée (murs, torches, piliers, coffres, salle au trésor, salle de boss, portail pour descendre plus profond). Niveau des ennemis croissant.
- **Ennemis** squelettes (guerrier, archer, mage, Seigneur des os) qui donnent de l'XP, de l'or et de l'équipement (5 raretés, affixes aléatoires, armes et boucliers visibles dans leurs mains).
- **Équipement** : arme, main gauche, casque, armure, jambières, cape, amulette ; chaque pièce modifie le personnage visuellement (armes, casque, cape, teinte de matière).
- **Inventaire** (I) : poupée 3D mise à jour en direct, icônes 3D, comparaison dans les infobulles, vente au village, jet dans le donjon.
- **Progression** : XP, niveaux, 3 points de compétence par niveau (attributs + 2 capacités).
- **Quêtes** : 1 donnée par le PNJ Aldric (« Purger la crypte »), 2 sur le panneau d'affichage (« Chasseur de mages », « Le Seigneur des os »). Suivi dans le HUD et le journal (J).
- **D�sert (Sablerouge)** : accessible d�s le d�but par l'arche � l'ouest du village (et par une arche � c�t� du camp de Givrenord), sans qu�te requise. Dunes, oasis, cactus, vent de sable, camp d'arriv�e. Trois donjons aux entr�es signal�es dans le d�sert :
  - **Grotte des Scarab�es** : 1 �tage, petite, sans boss, avec un coffre contenant 3 objets �piques ou mieux.
  - **Mine abandonn�e de Sablerouge** : 2 �tages, un Gardien des sables au 1er (qui ouvre le portail vers le 2e), un bon coffre au 2e.
  - **Gouffre des Anciens** : 4 �tages, un boss aux �tages pairs (Gardien des sables � l'�tage 2, Roi des sables � l'�tage 4 avec un bon coffre).
- **Vent** : arbres, herbe, fleurs et buissons se balancent par rafales (shader `wind_foliage.gdshader`, plus fort à Givrenord). Les rochers et cailloux restent fixes.
- **Cycle jour/nuit** (village et Givrenord, pas dans les donjons) : une journée dure 8 minutes. Soleil et lune, étoiles, aube et crépuscule colorés, lampes qui s'allument la nuit, horloge sous le nom de la zone. L'heure est sauvegardée.
- **Biome enneigé (Givrenord)** : une fois les 3 premières quêtes rendues, un portail glacé apparaît dans l'arche à l'est du village. Neige qui tombe, pins enneigés, lacs gelés, camp avec bonhommes de neige, squelettes gelés et crypte du Roi de givre. Le trappeur Ragnar y donne 2 quêtes (« Gibier de givre », « Le Roi de givre »). L'arche de retour ramène au village.
- Sauvegarde automatique à l'entrée du village et via le menu pause.

## Structure
- `scripts/` : logique du jeu (`game_state.gd`, `item_db.gd`, `town.gd`, `dungeon.gd`, `player.gd`, `enemy.gd`, ...)
- `scripts/ui/` : interface (HUD, inventaire, compétences, quêtes, menu)
- `scripts/water.gdshader` : shader d'eau
- Les dossiers `obj`/`fbx` des assets sont ignorés par Godot via `.gdignore` (seuls les glTF/GLB sont importés).
