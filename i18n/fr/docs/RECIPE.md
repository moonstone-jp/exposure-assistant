# Assistant d'exposition — Spécification de mise en œuvre (version 1.0.2)

Ceci est une spécification qui décrit, sous leur forme achevée, les exigences auxquelles doit satisfaire l'outil nommé Assistant d'exposition. Ce n'est pas un mode d'emploi de fabrication. La méthode de mise en œuvre est décidée par le Muse qui fabrique l'outil, à sa façon, en consultant son utilisateur. Si l'on veut donner une forme différente des exigences, on le fait après avoir consulté l'utilisateur.

Le guide d'entrée est le `SKILL.md` inclus, les textes d'aide par fabricant se trouvent dans `docs/help/`, et la forme correcte de l'apparence des écrans se trouve dans `docs/reference/`.

(Remarque : le nom de distribution de cet outil est « Assistant d'exposition ». Le nom de l'application personnelle de l'auteur du projet n'apparaît ni sur les écrans ni dans les textes. Le propriétaire peut, par la suite, donner à son propre écran le nom qu'il souhaite.)

## Positionnement de cet outil

- **Ce qui vient au premier plan, c'est « l'exposition ».** Le rôle principal est de proposer des repères pour l'ouverture / la vitesse d'obturation / la sensibilité ISO, et, dans la proposition, les trois valeurs de l'exposition s'affichent le plus grand et en premier.
- **L'ajustement de la couleur est un « assaisonnement ».** La température de couleur et la correction colorée apparaissent derrière l'exposition, comme un assaisonnement de l'expression. Ni le nom de l'outil ni les titres des écrans n'affichent le nom de la fonction d'ajustement de la couleur.
- L'objet visé est, de façon générale, « tout ce que l'on veut photographier en blanc » (robe de mariée, paysage de neige, produit blanc, mur ou bâtiment blanc, etc.). La fabrication ne se rapproche ni d'un sujet particulier, ni d'une personne particulière, ni d'un modèle particulier.
- L'écran est une application Web qui s'ouvre dans le navigateur du smartphone du propriétaire, et elle est créée comme un espace de Muse. Elle ne prend pas la forme d'une autre application à installer.
- Il n'existe aucune fonction de commande à distance de l'appareil photo. Cet outil ne propose que des « repères pour les valeurs de réglage » ; les réglages réels sont effectués par le propriétaire sur son propre appareil photo.
- La mesure s'effectue entièrement dans l'appareil, et aucune image n'est envoyée à l'extérieur.

## Préalables, en toute honnêteté (idée affichée aussi sur les écrans)

- Sur l'image de l'appareil photo du smartphone, la balance des blancs automatique du smartphone s'applique déjà. Il n'est donc pas possible de mesurer directement, à partir de l'image, la température de couleur absolue de la source de lumière.
- La mesure de cet outil repose sur une méthode de correction relative. Elle mesure à quel point « l'endroit qui devrait être blanc » dans l'écran paraît actuellement tiré vers le jaune / le bleu ou le vert / le magenta, et propose, comme valeur à régler sur l'appareil photo, une valeur dans le sens qui annule cet écart.
- Les valeurs proposées ne sont pas une mesure absolue, mais un « point de départ pour l'affinage ». Ce préalable est transmis à l'utilisateur sous une forme visible : dans la section « Remarque en toute honnêteté » de l'aide à l'utilisation, et par la ligne qui se trouve à la fin du panneau de proposition.

## Composition des écrans

### Forme générale

- Tout en haut de l'écran, ni titre ni texte explicatif ne s'affichent (le nom apparaît du côté du cadre de l'écran). Le premier élément est la rangée des onglets.
- Il y a 5 onglets : **Mesure en direct / Mesure à partir d'une photo / Enregistrements et apprentissage / Réglages / Aide à l'utilisation**.
- Les 5 boutons des onglets sont unifiés en jaune. L'onglet sélectionné est en jaune soutenu + gras + contour intérieur sombre ; les onglets non sélectionnés sont dans le même jaune, atténué.
- Tout en bas de l'écran, on assure une marge qui ne chevauche pas la navigation système du smartphone (la plus grande des deux valeurs entre la marge inférieure de la zone de sécurité et 2.5rem).
- **Sur les écrans de mesure (Mesure en direct / Mesure à partir d'une photo), aucun texte explicatif ne s'affiche.** L'orientation repose sur les noms des boutons et sur les libellés de lecture à voix haute attachés aux boutons. Les textes explicatifs sont rassemblés dans « Aide à l'utilisation ». Les seules exceptions sont les avertissements qui doivent inciter à agir (attention lorsque la fiabilité de la lecture est faible) et les courtes remarques attachées à la proposition.
- Les enregistrements et les réglages sont conservés dans l'emplacement côté serveur de l'écran (de l'espace) lui-même. La fabrication ne repose pas uniquement sur le stockage local du navigateur : même après fermeture et réouverture, les enregistrements, les réglages et l'apprentissage subsistent.

### Questions sur l'appareil photo au premier lancement

- Au premier lancement, lorsqu'aucun réglage n'a encore été enregistré, un écran demandant l'appareil photo s'affiche avant l'écran principal. Il ne s'affiche pas pour les personnes dont les réglages sont déjà enregistrés. Le choix de « Autre / générique » vaut aussi comme une réponse déjà donnée.
- Composition : titre « Dites-nous quel appareil photo vous utilisez » / une ligne d'explication (selon le fabricant choisi, la façon de présenter les valeurs proposées et la terminologie de l'aide changent. Modifiable plus tard dans l'écran des réglages) / boutons des fabricants (8, disposés en 2 colonnes) / champ de saisie du nom du modèle (facultatif) / bouton « Commencer avec cet appareil photo ».
- Cet écran s'affiche avant le réglage de la langue, donc en japonais.
- L'écran de référence est `docs/reference/onboarding.jpg`.

### Mesure en direct

- Avant le démarrage : l'emplacement de l'image a un fond sombre, et seuls s'affichent la phrase « Touchez l'endroit que vous voulez prendre comme référence du blanc. » et le bouton « Démarrer l'appareil photo ». L'élément d'image reste masqué jusqu'à ce que l'image commence à défiler (car, si l'on affiche un élément d'image vide, le repère de lecture standard du navigateur s'affiche étiré, ce qui provoque un incident).
- Pendant le fonctionnement : lorsque vous touchez l'image, cet endroit est mesuré. Un marqueur en forme de cercle apparaît à l'endroit touché. Pendant le fonctionnement, la mesure se répète environ toutes les 350 millisecondes, et la proposition est mise à jour à chaque fois. La position initiale du point de mesure est au centre de l'écran, légèrement vers le haut.
- **Le bouton d'arrêt s'affiche en superposition, en haut à droite de l'image.** S'il s'affichait au bord inférieur de l'écran, il chevaucherait la navigation système d'Android (bouton d'affichage des tâches) et deviendrait impossible à presser.
- Rangée de l'aperçu et de la prise de vue simultanée : sous l'image, le bouton « Appui long pour l'aperçu » et, à sa droite, un bouton de prise de vue rond (48 pixels de diamètre) sont alignés dans la même rangée.
  - Aperçu par appui long : pendant que l'on appuie, l'apparence après correction s'affiche en superposition sur l'image, accompagnée du badge de la valeur en kelvins proposée. Le rapprochement de couleur de l'aperçu tire aussi dans la direction du mode d'expression sélectionné (chaud si tons chauds, froid si tons froids). Il ne prend pas une forme qui tirerait toujours vers le blanc en ignorant le mode. Le calcul détaillé se trouve dans « Calcul de l'aperçu ».
  - Prise de vue simultanée : lorsque l'on appuie sur le bouton de prise de vue, l'image de cet instant est capturée en 2 exemplaires : un exemplaire tel quel, sans correction, et un exemplaire auquel on a appliqué la même correction que l'aperçu. Lorsqu'il n'y a encore aucune mesure, le bouton est dans un état où l'on ne peut pas appuyer, et la raison en est indiquée sous le bouton. Les 2 images capturées s'affichent côte à côte, chacune peut être enregistrée sur l'appareil, et il existe aussi un bouton pour les effacer ensemble. Les titres sont « Sans correction » et « Avec correction (valeur en kelvins) ». Le traitement de capture est limité à une largeur de 1280 pixels au maximum et à une qualité JPEG de 0.85. Les détails se trouvent dans « Prise de vue simultanée ».
- L'écran de référence est `docs/reference/live.jpg` (état avant démarrage).

### Mesure à partir d'une photo

- Le texte de l'emplacement où l'on choisit un fichier est « Choisissez une photo ».
- La photo s'affiche, et l'endroit touché est mesuré par la même méthode que la mesure en direct. La proposition s'affiche dans le panneau commun avec la mesure en direct (décrit plus loin). L'aperçu par appui long fonctionne de la même façon pour la photo. La prise de vue simultanée est une fonction réservée à la mesure en direct.
- L'écran de référence est `docs/reference/photo.jpg`.

### Panneau de proposition (commun à la mesure en direct et à la mesure à partir d'une photo)

Dès avant la mesure, seul le changement de mode d'expression s'affiche (lorsqu'il n'y a pas de mesure, une carte « Aucune mesure pour le moment » l'accompagne). Après la mesure, les éléments s'affichent dans l'ordre suivant.

1. **Façon de rapprocher la couleur (mode d'expression)** : titre « Façon de rapprocher la couleur (mode d'expression) » et 3 boutons « Blanc tel quel / Tons chauds / Tons froids ». Lorsqu'on change de mode, la proposition est recalculée à partir de la même mesure.
2. **Repère d'exposition (pour la photographie en mode manuel)** : les 3 valeurs — ouverture (valeur F) / obturateur / sensibilité ISO — s'affichent en grands caractères. Une remarque sur l'assemblage les accompagne. La luminosité de la scène (valeur de mesure de l'EV) s'affiche aussi, en petit.
3. **Degré de flou d'arrière-plan** : changement en 5 niveaux (Montrer jusqu'à l'arrière-plan / Fermer un peu / Standard / Faire jouer le flou / Flouter au maximum). La valeur initiale est déterminée par la préférence de flou des réglages. Lorsqu'on la change, l'ouverture de l'exposition suit.
4. **Repère de couleur** : la valeur en kelvins s'affiche en grands caractères (le libellé est l'appellation de la température de couleur chez le fabricant). Un repère en mots pour le domaine de la lumière (par exemple : proche de la lumière du jour, domaine allant du ciel couvert à l'ombre) l'accompagne. Une barre de l'écart bleu ⇔ jaune et une phrase qui exprime en mots l'écart du point de mesure s'affichent. Lorsqu'il existe une tendance au vert ou au magenta, ce fait est également inclus dans une phrase. Lorsque la fiabilité de la lecture est faible (fiabilité inférieure à 0.35, voir plus loin), un avertissement invitant à toucher à nouveau une partie blanche d'une luminosité apaisée s'affiche. Lorsqu'une correction par l'apprentissage est en vigueur, une ligne à cet effet s'affiche.
5. **Correction colorée et création d'image** : la correction sur 2 axes s'affiche avec l'appellation et la notation du fabricant (par exemple : B4 / G6). À côté de la correction se trouve un bouton « Voir comment régler sur l'appareil photo », qui permet d'aller à l'aide à l'utilisation. Le repère de création d'image s'affiche sous le nom de la fonction de création d'image du fabricant. Une phrase expliquant la raison de ce choix de création d'image l'accompagne aussi. Lorsqu'une conversion propre au fabricant est nécessaire, la remarque de conversion s'affiche près d'ici (voir « Notations et conversions par fabricant »).
6. **Bouton d'enregistrement** : « Quand vous avez affiné et que cela vous plaît, saisissez les réglages ». Lorsqu'on appuie, le champ de saisie de l'enregistrement (décrit plus loin) s'ouvre.
7. Sous le panneau, une seule ligne de remarque en toute honnêteté s'affiche : « Les valeurs proposées sont des repères. Pour finir, fiez-vous à l'écran arrière et à vos yeux. »

## Calcul de la mesure

La mesure est un calcul déterministe qui s'effectue entièrement dans l'appareil. Les entrées sont les pixels d'une zone circulaire centrée sur l'endroit touché (le rayon vaut 9 % du petit côté de l'image) et la luminance moyenne de l'ensemble de l'écran. En mesure en direct, l'image est réduite à une largeur de 480 pixels au maximum pour la mesure. En mesure à partir d'une photo, la photo est réduite à une largeur de 1280 pixels au maximum pour la mesure.

### Écart de couleur

- Les valeurs sRGB des pixels sont converties en RGB linéaire : `線形 = s/12.92（s ≦ 0.04045 のとき）`, sinon `線形 = ((s + 0.055) / 1.055) ^ 2.4`. Ici, `s` est une valeur normalisée entre 0 et 1.
- La couleur moyenne (RGB linéaire) de la zone de mesure est notée lr / lg / lb (chaque composante est limitée à un plancher de 0.0008).
- Écart dans la direction du jaune : `warmBias = clamp(log2(lr / lb) × 0.55, -1, 1)`. Le + correspond au jaune.
- Écart dans la direction du vert : `greenBias = clamp(log2(lg / √(lr × lb)) × 0.9, -1, 1)`. Le + correspond au vert, le − au magenta.
- Luminosité du point de mesure : `pointLuma = clamp((0.2126×lr + 0.7152×lg + 0.0722×lb) ^ 0.45, 0, 1)`. Elle sert à déterminer le repère de création d'image.

### Valeur en kelvins

- La référence est 5200K (équivalent du préréglage lumière du jour). Plus le point de mesure tire vers le jaune, plus la valeur en kelvins proposée baisse ; plus il tire vers le bleu, plus elle monte.
- Valeur en kelvins de la mesure elle-même (sans apprentissage ni mode) : `rawKelvin = clamp(100単位に丸めた (5200 − warmBias × 4200), 2500, 10000)`.
- Valeur en kelvins proposée : `kelvin = clamp(100単位に丸めた (5200 − warmBias × 4200 + 学習のケルビン補正 + 表現モードの寄せ幅), 2500, 10000)`.
- Le repère en mots pour la valeur en kelvins s'affiche selon les bandes suivantes.
  - 2800 ou moins : domaine de la lumière chaude profonde de la bougie et de la lampe à incandescence
  - 3300 ou moins : lumière chaude proche du tungstène (3200K)
  - 4200 ou moins : domaine de la lumière intérieure des lampes fluorescentes et des LED
  - 4900 ou moins : lumière proche du matin et du soir par ciel couvert
  - 5600 ou moins : proche de la lumière du jour (5200K) et de la lumière du soleil (5500K)
  - 6800 ou moins : domaine allant du ciel couvert (6000K) à l'ombre (7000K)
  - Au-delà : domaine de la lumière froide tirant vers l'ombre et le ciel bleu

### Correction colorée (2 axes)

- Premier axe (bleu ⇔ ambre, le + est du côté B) : `shiftBA = clamp(丸めた (warmBias × 4) + 学習の第1軸補正, -9, 9)`.
- Deuxième axe (vert ⇔ magenta, le + est du côté G) : `shiftMG = clamp(丸めた (−greenBias × 26 × 0.35) + 学習の第2軸補正, -9, 9)`. Dans une mesure tirant vers le vert, la proposition va du côté M ; dans une mesure tirant vers le magenta, elle va du côté G.
- Choix de la phrase d'écart : lorsque `|warmBias| < 0.08`, c'est la phrase sans écart ; lorsque `warmBias > 0`, c'est la phrase du jaune ; lorsque `warmBias < 0`, c'est la phrase du bleu. Lorsque `|greenBias| ≧ 0.12`, le fait d'une tendance au vert / au magenta s'ajoute à la même phrase.

### Luminosité (EV) et fiabilité

- La luminance moyenne de l'ensemble de l'écran est obtenue en échantillonnant grossièrement l'ensemble (le pas vaut petit côté ÷ 60) et en moyennant la luminance du RGB linéaire `0.2126×lr + 0.7152×lg + 0.0722×lb`.
- `EV100 = clamp(9 + log2(max(平均輝度, 0.004) / 0.35), 1, 16)`. Une luminance moyenne proche de 0.35 correspond à EV 9 dans cette conversion ; comme l'exposition de l'image du smartphone est normalisée, il s'agit d'un repère et non d'un EV absolu.
- La fiabilité est la proportion de « pixels utilisables » dans la zone de mesure. Un pixel utilisable est un pixel dont le canal maximal est inférieur à 254 et dont le canal minimal est supérieur à 6 (la fiabilité baisse lorsqu'il y a beaucoup de blancs brûlés ou de noirs bouchés). Lorsque la fiabilité est inférieure à 0.35, un avertissement invitant à toucher à nouveau s'affiche dans le panneau de proposition.

## Assemblage de l'exposition

L'ouverture est déterminée par le degré de flou, et la vitesse d'obturation et la sensibilité ISO sont déterminées par la luminosité de la scène (EV100) et par la façon de voir le bruit.

### Ouverture (correspondance avec le degré de flou)

| Degré de flou | Ouverture visée |
|---|---|
| Montrer jusqu'à l'arrière-plan | F11 |
| Fermer un peu | F8 |
| Standard | F5.6 |
| Faire jouer le flou | F2.8 |
| Flouter au maximum | F1.8 |

Les crans d'ouverture que l'on peut choisir dans la saisie d'un enregistrement sont F1.4／1.8／2.0／2.8／3.5／4.0／5.6／8／11／16／22.

### Obturateur et ISO

- Lorsque la façon de voir le bruit est « augmenter volontiers l'ISO, en partant du principe que le bruit sera traité au développement » : l'obturateur de référence est 1/125, et le plafond de l'ISO est 32000.
- Lorsque c'est « bruit contenu (ISO contenu) » : l'obturateur de référence est 1/60, et le plafond de l'ISO est 6400.
- L'assemblage suit l'ordre suivant. On pose `必要EV = log2(絞り² / 基準シャッター)` et `感度上昇段数 = 必要EV − EV100`.
  1. Lorsque le nombre de crans d'augmentation de la sensibilité est inférieur ou égal à 0 (la lumière suffit) : l'ISO reste à 100, et l'obturateur prend le cran standard le plus proche de `絞り² / 2^EV100`. La remarque est dans l'esprit de : « La lumière suffit. Avec l'ISO au minimum, à 100, la gradation du blanc est conservée de la plus belle façon. »
  2. Lorsque l'ISO nécessaire (`100 × 2^感度上昇段数`) est inférieur ou égal au plafond : l'obturateur est fixé à l'obturateur de référence, et l'ISO est arrondi au premier cran standard qui dépasse la valeur nécessaire. La remarque est, en mode volontariste, dans l'esprit de : « L'obturateur est fixé à la limite du bougé, et la lumière manquante est gagnée par l'ISO. Cet assemblage part du principe que le bruit peut être traité au développement. » ; en mode contenu, dans l'esprit de : « L'obturateur est descendu jusqu'à (la référence) pour contenir l'ISO. Le descendre davantage exposerait au bougé, donc l'ISO n'est augmenté que de ce qui manque. »
  3. Lorsque même le plafond de l'ISO ne suffit pas : l'ISO est mis au plafond, et l'obturateur est descendu jusqu'au cran standard le plus proche de `絞り² / (2^EV100 × (上限 / 100))`. La remarque est dans l'esprit de : « L'ISO est monté jusqu'au plafond. L'obturateur n'est descendu que de ce qui manque encore. Attention au bougé ; un trépied rassure. »
- Les crans standard de l'ISO sont 100／125／160／200／250／320／400／500／640／800／1000／1250／1600／2000／2500／3200／4000／5000／6400／8000／10000／12800／16000／20000／25600／32000.
- Les crans standard de l'obturateur sont les crans courants de 1/8000 à 30 secondes (notation en fractions comme 1/125, 1/60 ; notation en secondes à partir de 1 seconde). « Le plus proche » est le cran dont la différence en logarithme (log2) est la plus petite.

### Repère de création d'image (concept)

La création d'image proposée est d'abord déterminée comme un concept, puis convertie vers le nom du fabricant par la correspondance de « Notations et conversions par fabricant ».

- Lorsque la luminosité du point de mesure (pointLuma) est supérieure à 0.82 : type fidèle. La raison est dans l'esprit de : « Le point de mesure est dans une scène très lumineuse. Pour contenir les blancs brûlés et conserver la texture du blanc, le type fidèle est sûr. »
- Lorsque EV100 est inférieur à 6.5 : type neutre. La raison est dans l'esprit de : « Dans une scène sombre, augmenter trop le contraste écrase le blanc. Conservez la gradation avec le type neutre, et finissez au développement. »
- Sinon : type standard. La raison est dans l'esprit de : « En cas de doute, le type standard. L'équilibre entre l'éclat du blanc et la tenue de l'ensemble est bon. »

## Calcul de l'aperçu

- L'aperçu est un affichage où l'on applique à l'ensemble de l'image le gain par canal qui rend le point de mesure visiblement blanc / gris neutre. Le gain est fixé par la mesure au moment où l'aperçu commence ; pendant que l'on appuie, l'image ne vacille pas avec les mises à jour de la mesure. Le réaffichage est limité à environ 11 images par seconde, et le traitement se fait jusqu'à une largeur de 480 pixels.
- Calcul du gain (on note lr / lg / lb la couleur moyenne, en RGB linéaire, du point de mesure, et avg leur moyenne) :
  - Gain brut : `rawR = avg / lr`, `rawG = avg / lg`, `rawB = avg / lb`. On normalise sur la base du vert (on divise chaque gain par rawG).
  - Ajout de la correction colorée : `ba = shiftBA × 0.022`, `mg = shiftMG × 0.02`. Rapprochement du mode d'expression : `tint = モードの寄せ幅 × 0.00012`.
  - `r = clamp(rawR × (1 − ba × 0.6) × (1 + tint), 0.55, 1.9)`
  - `g = clamp(rawG × (1 + mg), 0.55, 1.9)`
  - `b = clamp(rawB × (1 + ba) × (1 − tint), 0.55, 1.9)`
- Les gains extrêmes provoquent de l'écrêtage et une rupture des couleurs, on les contient donc entre 0.55 et 1.9.

## Prise de vue simultanée

- La prise de vue simultanée est une fonction de la mesure en direct. À partir de l'image de cet instant, 2 images sont capturées : une sans correction, et une corrigée avec le même gain que l'aperçu (jusqu'à une largeur de 1280 pixels, qualité JPEG 0.85).
- Les 2 images s'affichent côte à côte sur place, et chacune peut être enregistrée sur l'appareil. La paire n'existe que dans l'écran tant qu'elle n'a pas été jointe à un enregistrement et enregistrée ; une fois jointe et enregistrée, elle est consommée (elle disparaît de l'écran).
- Les 2 images jointes à un enregistrement sont enregistrées côté serveur avec l'enregistrement, et s'affichent aussi côte à côte dans la liste des enregistrements. Sur l'image avec correction, la remarque « approximation côté smartphone » est jointe à chaque affichage. Lorsqu'on supprime un enregistrement, les images jointes disparaissent aussi avec lui.

## Modes d'expression (façon de rapprocher la couleur)

- Les 3 modes d'expression sont tous actifs en permanence, et au départ, c'est « Blanc tel quel ». Le changement de mode s'affiche dès avant la mesure.
- Les amplitudes de rapprochement standard sont : Blanc tel quel = 0K, Tons chauds = +400K, Tons froids = −400K. L'amplitude de rapprochement s'ajoute à la valeur en kelvins proposée, et se reflète dans le même sens dans le rapprochement de couleur de l'aperçu.
- L'amplitude de rapprochement est ajustée par l'apprentissage (voir « Calcul de l'apprentissage »). Lorsque l'apprentissage est en vigueur, c'est l'amplitude ajustée qui est utilisée.

## Notations et conversions par fabricant

Les valeurs proposées elles-mêmes (kelvins, correction sur 2 axes, exposition) sont communes à tous les fabricants. Ce qui diffère, c'est uniquement « comment cette valeur s'appelle côté appareil photo, et où elle se règle ». Tant qu'aucun fabricant n'est sélectionné (Autre / générique), elles s'affichent en termes généraux (température de couleur, correction de teinte), et aucune appellation propre à un fabricant particulier n'est affirmée.

| Fabricant | Appellation de la température de couleur | Appellation de la correction | Appellation de la création d'image | Noms de création d'image (type fidèle / type neutre / type standard) |
|---|---|---|---|---|
| Canon | Balance des blancs (réglage K) | Décalage WB | Style d'image | Réglage fidèle / Neutre / Standard |
| Nikon | Balance des blancs (réglage de la température de couleur) | Réglage fin de la balance des blancs | Picture Control | Uniforme / Neutre / Standard |
| Sony | Balance des blancs (réglage de la température de couleur) | Correction de teinte | Apparence créative | FL (aspect film) / NT (neutre) / ST (standard) |
| Fujifilm | Balance des blancs (réglage de la température de couleur) | Décalage WB | Simulation de film | ETERNA／Cinéma (ou PRO Neg. Std)／PRO Neg. Std／PROVIA／Standard |
| OM System | Balance des blancs (CWB) | Correction de la balance des blancs | Mode Image | Muted／Natural (finition faible)／Natural |
| Panasonic | Balance des blancs (réglage de la température de couleur) | Réglage fin de la balance des blancs | Style photo | Uniforme / Naturel / Standard |
| Leica | Réglage de la température de couleur | Correction colorée (pas de saisie numérique) | Mode Film | Naturel / Naturel / Standard |
| Autre / générique | Température de couleur | Correction de teinte | Réglage de création d'image | Type fidèle / Type neutre (faible contraste) / Type standard |

L'affichage de la correction est : pour le premier axe, le côté B est positif (par exemple : B4), le côté A est négatif (par exemple : A2) ; pour le deuxième axe, le côté G est positif (par exemple : G6), le côté M est négatif (par exemple : M1) ; lorsque les deux sont à 0, c'est « ±0 ».

### Fabricants convertibles tels quels

- Pour Canon, Nikon et Panasonic, les noms et les sens des axes sont les mêmes que la proposition de l'outil, et la conversion se fait telle quelle. La température de couleur de Canon va de 2500 à 10000K, par crans de 100K.
- Les écrans de correction de Nikon et de Panasonic affichent G en haut et M en bas, ce qui inverse le haut et le bas par rapport à l'affichage M/G de l'outil ; l'aide attire l'attention sur ce point.

### OM System (arrondi au plafond)

- L'appellation du réglage de la température de couleur est CWB, et la plage de réglage va de 2000 à 14000K. La proposition de l'outil se trouve dans cette plage.
- La correction va jusqu'à ±7 sur chaque axe. Lorsque la proposition dépasse ±7, la valeur arrondie (valeur contenue dans ±7) est inscrite à côté de la proposition sur l'écran de mesure.

### Sony (plafond de la température de couleur)

- La plage de réglage de la température de couleur va de 2500 à 9900K. Lorsque la proposition de l'outil dépasse 9900K, une attention invitant à se régler sur 9900K s'affiche sur l'écran de mesure.
- Le pas des valeurs de correction (filtre couleur) est plus fin que le nombre de crans de l'outil, et le repère est d'abord de saisir le même chiffre. Le maximum de chaque axe est 7. Il n'est pas confirmé que le nombre de crans de l'outil et la valeur de Sony coïncident complètement dans leur effet, et ce fait est indiqué explicitement dans l'aide.

### Fujifilm (conversion vers R/B)

- L'écran de correction comporte 2 axes, R (rouge ⇔ cyan) et B (bleu ⇔ jaune), et ses axes diffèrent de ceux de la proposition de l'outil (bleu ⇔ ambre, magenta ⇔ vert). Les valeurs R / B converties sont inscrites à côté de la proposition sur l'écran de mesure.
- La conversion consiste à faire pivoter les 2 axes de 45 degrés pour les transposer dans les coordonnées R/B. En notant quantité B = quantité du côté B du premier axe, quantité A = quantité du côté A, quantité G = quantité du côté G du deuxième axe, quantité M = quantité du côté M :
  - `R ＝ (A量 − B量) ＋ (M量 − G量)`
  - `B ＝ (B量 − A量) ＋ (M量 − G量)`
  - R et B sont chacun contenus entre −9 et +9.
- Exemples de calcul :
  - Proposition « B4 » → R −4, B +4
  - Proposition « G6 » → R −6, B −6
  - Proposition « B4, G6 » → R −9 (le calcul donne −10, mais on le contient à la limite inférieure de −9), B −2
  - Proposition « A2, M1 » → R +3, B −1
- Pour cette conversion, le tableau de conversion officiel de Fujifilm n'a pas été confirmé ; l'aide indique explicitement qu'il faut la traiter comme un repère et l'ajuster en regardant le résultat.

### Leica (rapprochement vers la température de couleur)

- Sur les principaux modèles, il n'existe pas de rubrique permettant de saisir numériquement la quantité de correction. La direction bleu ⇔ ambre est la direction même de la température de couleur, on s'en rapproche donc en déplaçant la valeur du réglage de la température de couleur. La température de couleur après rapprochement est inscrite à côté de la proposition sur l'écran de mesure.
- Le calcul du rapprochement additionne et soustrait en mireds, en comptant 1 cran = environ 5 mireds : `寄せた色温度 ＝ 100単位に丸めた (1,000,000 / (1,000,000 / 提示ケルビン ＋ 第1軸の段階 × 5))`, et la plage est contenue entre 2000 et 11500K.
  - Exemple : 5100K, B4 → environ 4600K.
- La direction magenta ⇔ vert ne peut pas être rapprochée par la température de couleur. L'écran de mesure et l'aide indiquent que l'on rapproche seulement ce qui peut l'être par la température de couleur, et que le reste s'ajuste après la prise de vue.
- La plage du réglage de la température de couleur va de 2000 à 11500K, et la proposition de l'outil se trouve dans cette plage.

### Traitement des modèles où la valeur en kelvins ne peut pas être spécifiée directement

- On ne suit pas la ligne de partage modèle par modèle. La procédure de substitution est unifiée par cette rédaction : « S'il y a [température de couleur] dans le menu, utilisez-le. Sinon, suivez la procédure préréglage + correction. » C'est une forme où la personne qui l'utilise juge en regardant le menu de son propre appareil photo.
- L'ossature de la procédure de substitution consiste à choisir comme base le préréglage le plus proche de la proposition, et à rapprocher le reste de l'écart par la correction. Les repères de température de couleur des préréglages se trouvent, par fabricant, dans les textes d'aide (`docs/help/`).

## Enregistrements et apprentissage

### Saisie d'un enregistrement

- Le champ de saisie d'un enregistrement s'ouvre avec les valeurs proposées déjà inscrites. C'est une forme où le propriétaire les corrige vers les valeurs qu'il a réellement réglées et qui lui plaisent, puis les enregistre.
- Rubriques : scène (chaîne de caractères obligatoire, par exemple : un bâtiment blanc le soir) / température de couleur (valeur en kelvins) / sensibilité ISO / premier axe et deuxième axe de la correction colorée (dans la notation du fabricant, de −9 à +9) / ouverture (à choisir parmi les crans de valeurs F standard) / vitesse d'obturation (à choisir parmi les crans standard) / réglage de création d'image (à choisir parmi les noms de création d'image de ce fabricant) / mémo (facultatif).
- Lorsqu'il existe 2 images de prise de vue simultanée, une case à cocher « Joindre les 2 images de la prise de vue simultanée à cet enregistrement » s'affiche (état initial : du côté « joindre »). Si on les joint, les 2 images sont enregistrées avec l'enregistrement.
- Dans l'enregistrement, des valeurs qui n'apparaissent pas en surface sont aussi enregistrées ensemble : le mode d'expression du moment, la valeur en kelvins proposée (apprentissage et mode compris), la valeur en kelvins de la mesure elle-même (sans apprentissage ni mode). Elles servent de matériau à l'apprentissage.

### Liste des enregistrements

- Ils sont rangés du plus récent au plus ancien. Pour chaque enregistrement s'affichent : le nom de la scène / la date / le mode d'expression / une ligne des valeurs des réglages (ouverture, obturateur, sensibilité ISO, valeur en kelvins, correction sur 2 axes, nom de la création d'image) / l'écart entre la proposition et l'adoption (lorsqu'il existe une valeur en kelvins proposée) / les 2 images jointes (côte à côte) / le mémo / un bouton de suppression. Lorsqu'on supprime, les images jointes disparaissent aussi avec lui.

### État de l'apprentissage

- En tête de l'écran des enregistrements et de l'apprentissage, une carte de l'état de l'apprentissage s'affiche. Son contenu est : le nombre d'enregistrements / le nombre d'enregistrements comparables aux valeurs proposées / l'habitude en kelvins (de combien de kelvins il tend à rapprocher par rapport à la proposition pour que cela lui plaise) / l'habitude de correction colorée (médiane des 2 axes) / les amplitudes de rapprochement des modes d'expression (tons chauds et tons froids, avec mention si l'apprentissage les a ajustées) / les réglages de création d'image souvent utilisés.
- Lorsque l'apprentissage est désactivé dans les réglages, il est indiqué explicitement que les enregistrements subsistent, mais que les corrections ne sont pas reflétées.

### Calcul de l'apprentissage (côté serveur, agrégé à partir de tous les enregistrements conservés)

- Habitude en kelvins : pour les enregistrements en « Blanc tel quel », c'est la médiane de « valeur en kelvins adoptée − valeur en kelvins proposée ». S'il n'existe aucun enregistrement en « Blanc tel quel », on la remplace par la médiane, pour tous les enregistrements, de « valeur en kelvins adoptée − (valeur en kelvins de la mesure elle-même + amplitude de rapprochement standard de ce mode) ». On arrondit par unités de 50 kelvins.
- Habitude de correction colorée : pour tous les enregistrements, c'est la médiane des valeurs de correction adoptées elles-mêmes (séparément pour les 2 axes). Elle s'ajoute, arrondie à l'entier, à la correction proposée.
- Amplitude de rapprochement des modes d'expression : pour chaque mode, on ajoute à l'amplitude standard la médiane de « valeur en kelvins adoptée − (valeur en kelvins de la mesure elle-même + habitude en kelvins + amplitude de rapprochement standard) ». On arrondit par unités de 50 kelvins, et l'amplitude de rapprochement elle-même est contenue dans une plage de ±800 kelvins par rapport au neutre. L'amplitude de rapprochement de « Blanc tel quel » reste à 0.
- Création d'image souvent utilisée : le réglage de création d'image le plus souvent choisi dans les enregistrements.
- Ce n'est que lorsque l'apprentissage est activé que ces corrections sont reflétées automatiquement dans la proposition. Lorsque l'apprentissage est désactivé, les corrections sont à 0, et les amplitudes de rapprochement des modes utilisent les valeurs standard (l'amplitude de rapprochement elle-même reste en vigueur même si l'apprentissage est désactivé).

### Forme des données

- Enregistrement (pour 1 élément) : scène / mode d'expression / valeur en kelvins adoptée / 2 axes de correction / ouverture / obturateur / sensibilité ISO / nom de la création d'image / valeur en kelvins proposée (parfois absente) / valeur en kelvins de la mesure elle-même (parfois absente) / emplacement des 2 images de la prise de vue simultanée (uniquement pour les enregistrements auxquels elles sont jointes) / mémo / date et heure d'enregistrement.
- Réglages (conservés en 1 seul élément) : fabricant / nom du modèle / façon de voir le bruit / préférence de flou / présence ou absence d'apprentissage / langue d'affichage / date et heure de mise à jour. Le fait que les réglages soient ou non enregistrés détermine si les questions du premier lancement s'affichent.

## Réglages

Les rubriques sont les 6 suivantes. Lorsqu'on enregistre, elles sont conservées côté serveur et subsistent après réouverture.

- Fabricant (8 choix)
- Nom du modèle (facultatif)
- Façon de voir le bruit (2 choix : augmenter volontiers l'ISO, en partant du principe que le bruit sera traité au développement / bruit contenu (ISO contenu))
- Préférence de flou (Flouter fortement / Normal / Netteté sur l'ensemble)
- Apprentissage (bascule utiliser / ne pas utiliser)
- Langue d'affichage (japonais / anglais)

Valeurs initiales (lorsque rien n'a encore été enregistré) : le fabricant est Autre / générique, le nom du modèle est vide, la façon de voir le bruit est « Augmenter volontiers l'ISO », la préférence de flou est « Normal », l'apprentissage est utilisé, la langue d'affichage est le japonais.

Lorsqu'on change de fabricant, la notation des valeurs proposées et l'orientation de l'aide sont rédigées selon les appellations et les menus de ce fabricant. Tant qu'on est en Autre / générique, elles sont rédigées en termes généraux. La préférence de flou correspond à la valeur initiale du degré de flou du panneau de mesure (Flouter fortement → Faire jouer le flou, Normal → Standard, Netteté sur l'ensemble → Montrer jusqu'à l'arrière-plan).

## Aide à l'utilisation

Tous les textes explicatifs sont rassemblés ici. La composition est la suivante.

- En tête, la présentation de cet outil (même contenu que la présentation qui se trouvait en haut de l'écran) s'affiche.
- Vient ensuite l'orientation pour le fabricant et le nom du modèle sélectionnés.
- Carte « Ordre de saisie » : 1. Régler l'ouverture, la vitesse d'obturation et la sensibilité ISO (mode M) / 2. Régler la température de couleur (appellation du fabricant) / 3. Ajuster finement avec la correction (appellation du fabricant) / 4. Choisir la création d'image (appellation du fabricant) / 5. Faire une photo d'essai, vérifier le blanc sur l'écran arrière, et, si cela plaît, l'enregistrer dans cet outil.
- Texte par fabricant : comment régler la température de couleur / comment régler la correction colorée / réglage de la création d'image / comment régler l'exposition / procédure de substitution lorsque le réglage direct n'est pas possible. Le texte de référence est celui des textes de `docs/help/`, et le texte du fabricant sélectionné y entre tel quel (la section « Sources » des textes est un enregistrement de vérification et ne s'affiche pas sur l'écran). En mode Autre / générique, une procédure rédigée avec la terminologie commune à tous les fabricants s'affiche (exposition / température de couleur / schéma des 2 axes de correction / création d'image / procédure de substitution).
- La section d'explication de l'EV et la section de la remarque en toute honnêteté (préalable de la balance des blancs automatique côté smartphone, fait que les valeurs proposées sont un point de départ, fait que le jugement final revient aux yeux du propriétaire) s'affichent à la fin.
- Enfin, une section intitulée « Si l'appareil photo ne démarre pas » s'affiche. Son texte est le suivant. « Si vous appuyez sur “Démarrer l'appareil” et que l'appareil photo ne démarre pas, vérifiez dans les Réglages de votre téléphone → Applications → Muse que l'appareil photo est bien activé. Une fois l'accès refusé, l'écran ne peut plus vous le redemander : il faut le rétablir dans les réglages. Après l'avoir activé, rouvrez l'application Muse et réessayez. Sous Android, choisissez « Autoriser uniquement pendant l'utilisation de l'application » pour l'autorisation d'appareil photo. »
- L'écran de référence est `docs/reference/help-canon.jpg` (dans le cas de Canon).

## Langues

- Les langues des écrans sont le japonais et l'anglais. Elles se changent par la langue d'affichage des réglages, sont enregistrées et subsistent après réouverture. Seul l'écran des questions sur l'appareil photo au premier lancement est en japonais, car il s'affiche avant le réglage de la langue.
- Les appellations des fabricants et les noms de création d'image changent aussi, en anglais, vers les appellations de chaque fabricant. Le texte de référence des aides est le japonais ; sur les écrans en anglais, pour Canon et pour le générique, les textes de procédure en anglais s'affichent (la traduction des textes des autres fabricants relève de ce que le Muse qui fabrique prend en charge selon la langue de l'utilisateur).

## Comparaison avec les écrans de référence

Les détails d'apparence que les mots ne peuvent pas épuiser ont leur forme correcte dans les écrans de référence inclus. Après la fabrication, et après l'application d'une mise à jour, il existe, comme finition, une étape où l'on compare chaque écran avec l'écran de référence et où l'on corrige ce qui s'en écarte.

| Écran de référence | Écran |
|---|---|
| reference/onboarding.jpg | Questions sur l'appareil photo au premier lancement |
| reference/live.jpg | Mesure en direct (avant démarrage) |
| reference/photo.jpg | Mesure à partir d'une photo |
| reference/records.jpg | Enregistrements et apprentissage |
| reference/settings.jpg | Réglages |
| reference/help-canon.jpg | Aide à l'utilisation (Canon) |
