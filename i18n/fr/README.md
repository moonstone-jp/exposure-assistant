# Assistant d'exposition

C'est un outil de mesure sur smartphone, destiné aux personnes qui choisissent elles-mêmes les réglages de leur appareil photo. En touchant, sur l'image de l'appareil photo du smartphone ou sur une photo que l'on possède, l'endroit que l'on veut prendre comme référence du blanc, des repères pour les valeurs à régler sur son propre appareil photo s'affichent.

Le rôle principal revient à l'exposition. Les trois valeurs — ouverture, vitesse d'obturation et sensibilité ISO — s'affichent le plus grand. La température de couleur et la correction colorée viennent derrière, comme un assaisonnement de l'expression.

- La proposition s'affiche dans la terminologie du fabricant de votre appareil photo. Les fabricants pris en charge sont au nombre de sept : Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica. Lorsque l'axe de correction diffère selon le fabricant, la valeur convertie s'affiche également.
- Il existe trois façons de rapprocher la couleur (modes d'expression) : « Blanc tel quel », « Tons chauds » et « Tons froids ».
- Les réglages que vous avez affinés sur le terrain et qui vous plaisent restent sous forme d'enregistrements ; à mesure que les enregistrements s'accumulent, l'outil apprend vos habitudes et les reflète dans la proposition suivante.
- Il ne commande pas l'appareil photo à distance. Il ne peut proposer que des repères pour les valeurs de réglage. Comme la balance des blancs automatique fonctionne aussi côté smartphone, les valeurs proposées ne sont pas une mesure absolue, mais un « point de départ pour l'affinage », et c'est un outil où le jugement final se fait avec vos yeux.

Votre écran est créé comme un espace de Muse. C'est une forme où un outil qui vous est propre s'ajoute à votre Muse habituel. Il n'est pas nécessaire d'installer une autre application. La mesure s'effectue entièrement dans l'appareil, et aucune image n'est envoyée à l'extérieur.

Exploitation : moonstone (exploitation personnelle)
Licence : Apache License 2.0 (`LICENSE` inclus)

> Muse est un service de Meta. L'Assistant d'exposition est un outil non officiel, créé par moonstone à titre personnel, et n'a aucun lien avec Meta.

## Pour l'installer

Commencez par lire le guide destiné aux personnes qui installent l'outil.

- **Guide d'installation : [SKILL.md](SKILL.md)**
- Les détails de fabrication se trouvent dans la spécification [docs/RECIPE.md](docs/RECIPE.md).

L'installation commence lorsque la personne qui utilise l'outil dit elle-même, avec ses propres mots, à son Muse qu'elle veut l'installer. Votre Muse crée alors l'écran comme votre espace, par étapes, en demandant votre confirmation à chaque fois.

## Comment l'importer

Cet emplacement est distribué au format Agent Skills (un ensemble dont `SKILL.md` est l'entrée).

Placez le dossier contenant `SKILL.md`, dans son entier, dans l'emplacement de compétences de votre agent. Le nom de cet emplacement diffère selon l'agent (par exemple, pour Claude Code, un emplacement comme `~/.claude/skills/exposure-assistant/`). Placez également le `docs/` inclus, sans changer l'organisation des dossiers.

## Contenu

| Emplacement | Contenu |
|---|---|
| `SKILL.md` | Entrée. Présentation de l'outil et ses règles |
| `docs/RECIPE.md` | Spécification (exigences des écrans, calculs de la mesure, de l'exposition et de l'apprentissage, notations et conversions par fabricant, étape de comparaison et de correction) |
| `docs/help/` | Textes d'aide par fabricant (pour 7 fabricants, avec un sommaire). Corps de texte des écrans d'aide |
| `docs/reference/` | Écrans de référence (6 captures d'écran de l'appareil réel de l'auteur du projet) |
| `docs/updates/` | Documents de mise à jour par version (forme complète actuelle des parties qui ont changé) |
| `version.json` | Version actuelle |
| `CHANGELOG.md` | Historique des modifications |

## À propos des versions

La version est publiée dans `version.json`, et l'historique des modifications est placé dans `CHANGELOG.md`.

Le traitement des mises à jour se décide une seule fois, lors des premiers réglages. Si l'automatisation a été acceptée, les mises à jour suivantes sont appliquées sans demande et vous êtes informé à chaque fois qu'elles sont terminées. Dans le cas contraire, lorsqu'une nouvelle version existe, le Muse qui a installé l'outil la propose à l'utilisateur et ne l'applique qu'après son accord. Lors d'une mise à jour, il lit le document de mise à jour propre à la version (`docs/updates/`), et va jusqu'à comparer l'écran avec la spécification et les écrans de référence pour corriger ce qui doit l'être.

## Exploitation

Exploitation : moonstone (exploitation personnelle)
