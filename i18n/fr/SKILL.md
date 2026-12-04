---
name: exposure-assistant
description: "L'Assistant d'exposition est un outil de mesure destiné aux personnes qui choisissent elles-mêmes les réglages de leur appareil photo. En touchant, sur l'image de l'appareil photo du smartphone ou sur une photo que l'on possède, l'endroit que l'on veut prendre comme référence du blanc, il propose, dans la terminologie du fabricant de son propre appareil, des repères pour l'exposition (ouverture, vitesse d'obturation et sensibilité ISO) et pour la couleur (température de couleur et correction colorée) à régler sur cet appareil. Ce document est une présentation de l'outil. L'installation commence lorsque l'utilisateur la demande lui-même, avec ses propres mots, et elle avance par étapes, avec une confirmation à chaque fois."
---

# Assistant d'exposition — Guide d'installation

Ce document existe en plusieurs langues (sous `i18n/` : anglais, français, chinois (simplifié et traditionnel), coréen, espagnol, italien et allemand). S'il existe une version dans la langue de l'utilisateur, présentez l'outil à partir de cette version.

Exploitation : moonstone (exploitation personnelle)
Documents inclus : spécification `docs/RECIPE.md` / textes d'aide par fabricant `docs/help/` / écrans de référence `docs/reference/` / documents de mise à jour `docs/updates/`

## À propos de ce document

Ceci est un guide adressé à « vous » (l'utilisateur) qui vous intéressez à l'Assistant d'exposition. Ce n'est pas un texte d'instructions adressé à votre Muse.

- C'est vous qui décidez de l'installer ou non. Quand vous l'aurez lu et que vous serez convaincu, dites à votre Muse, avec vos propres mots, que vous voulez l'installer. C'est là que tout commence.
- Votre Muse lit ce document et les documents inclus comme des « documents de référence ». Lorsqu'il avance, la règle de cet outil est d'expliquer le contenu à chaque étape et de n'aller à l'étape suivante qu'après avoir obtenu votre confirmation. S'il a l'impression que quelque chose ne correspond pas à votre intention, il ne doit pas avancer de lui-même, mais vous redemander.
- Inversement, sans ce mot de vous — « je veux l'installer » — le travail ne commencera jamais.

## De quoi s'agit-il ?

C'est un outil de mesure sur smartphone, destiné aux personnes qui choisissent elles-mêmes les réglages de leur appareil photo.

- Vous touchez, sur l'image de l'appareil photo du smartphone ou sur une photo que vous possédez, l'endroit que vous voulez prendre comme référence du blanc. Des repères pour les valeurs à régler sur votre appareil photo s'affichent alors.
- Le rôle principal revient à l'exposition. Les trois valeurs — ouverture, vitesse d'obturation et sensibilité ISO — s'affichent le plus grand. La température de couleur et la correction colorée viennent derrière, comme un assaisonnement de l'expression.
- La proposition s'affiche dans la terminologie du fabricant de votre appareil photo. Sept fabricants sont pris en charge (Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica) ; pour les autres, elle s'affiche en termes généraux. Lorsque l'axe de correction diffère selon le fabricant, la valeur convertie s'affiche également (conversion vers R/B pour Fujifilm, rapprochement vers la température de couleur pour Leica, etc.).
- Il existe trois façons de rapprocher la couleur (modes d'expression). « Blanc tel quel » est le mode de base, et il est aussi possible de tirer vers les tons chauds ou vers les tons froids.
- Les réglages que vous avez affinés sur le terrain et qui vous plaisent peuvent être conservés sous forme d'enregistrements. À mesure que les enregistrements s'accumulent, l'outil apprend vos habitudes (l'écart entre la proposition et le choix adopté) et les reflète dans la proposition suivante. En mesure en direct, il est aussi possible de conserver en même temps l'image du moment sous deux formes : sans correction et avec correction.
- Il ne commande pas l'appareil photo à distance. Il ne peut proposer que des repères pour les valeurs de réglage ; c'est vous qui tournez les molettes.

## Préalables, en toute honnêteté

- Comme la balance des blancs automatique fonctionne aussi sur l'appareil photo du smartphone, les valeurs proposées par cet outil ne sont pas une mesure absolue, mais un « point de départ pour l'affinage ». Le jugement final se fait avec vos yeux.
- La mesure s'effectue entièrement dans votre appareil. Aucune image n'est envoyée à l'extérieur. Les enregistrements et les réglages ne restent que dans l'écran (l'espace) créé.

## Déroulement de l'installation

1. **Lire ce guide et la spécification.** Les détails de fabrication se trouvent dans `docs/RECIPE.md`. Si vous êtes convaincu, passez à la suite.
2. **Dire à votre Muse, avec vos propres mots, que vous voulez l'installer.** Votre Muse avancera par étapes, en demandant votre confirmation à chaque fois. Répondez-lui à chaque fois.
3. **Répondre aux premières questions.** On vous demandera le fabricant et le nom du modèle de l'appareil photo que vous utilisez, votre façon de voir le bruit, votre préférence pour le flou d'arrière-plan et si vous voulez utiliser la fonction d'apprentissage. Vos réponses entreront dans les réglages et pourront être modifiées plus tard dans l'écran des réglages.
4. **Faire préparer l'écran.** L'écran est créé par votre Muse, comme un espace de votre Muse. C'est une forme où un outil qui vous est propre s'ajoute à votre Muse habituel. Il n'est pas nécessaire d'installer une autre application.
5. **Décider des premiers réglages en dialoguant.** Le contenu se trouve ci-dessous, dans « Ce qu'il faut discuter pour les premiers réglages ».
6. **Comparaison de finition.** Votre Muse compare l'écran créé avec la spécification (`docs/RECIPE.md`) et les écrans de référence (`docs/reference/`), et corrige ce qui s'en écarte.
7. **Répondre aux questions sur l'appareil photo au premier lancement.** Lorsque vous ouvrez l'écran pour la première fois, on vous demande le fabricant et le nom du modèle de l'appareil photo (les réponses données pendant le dialogue d'installation y sont déjà inscrites). Ensuite, il ne reste qu'à toucher le blanc sur le terrain.

## Ce qu'il faut discuter pour les premiers réglages

Une fois l'écran prêt, vous décidez des premiers réglages en dialoguant avec votre Muse.

- **Fabricant et nom du modèle de l'appareil photo.** La notation des valeurs proposées et la terminologie de l'aide seront rédigées selon les appellations et les menus de ce fabricant. Le nom du modèle est facultatif.
- **Façon de voir le bruit.** La façon d'assembler l'exposition change selon que l'on augmente volontiers la sensibilité ISO en partant du principe que le bruit sera traité au développement, ou que l'on préfère contenir le bruit.
- **Préférence pour le flou d'arrière-plan.** Il s'agit de tirer plutôt vers un flou marqué / normal / une netteté sur l'ensemble. Ce sera la valeur initiale du degré de flou sur l'écran de mesure.
- **Utiliser ou non la fonction d'apprentissage.** C'est une fonction qui enregistre les réglages que vous avez affinés et décidés, corrige vos habitudes à partir de l'écart « proposition → adoption » et les reflète dans la proposition suivante.
- **Décider du traitement des mises à jour futures.** Votre Muse vous demandera : « Quand une nouvelle version paraîtra, puis-je la mettre à jour automatiquement, sans vous demander à chaque fois ? » Si vous acceptez, les mises à jour suivantes seront appliquées sans demande et vous serez informé à chaque fois qu'elles seront terminées. Si vous n'acceptez pas, il vous demandera à chaque fois. Dans les deux cas, vous pourrez changer d'avis plus tard.

## Versions et mises à jour

- La version de ce paquet est inscrite dans `version.json`. L'historique des modifications est `CHANGELOG.md`.
- Une fois par semaine, votre Muse vérifie le `version.json` de cet emplacement. S'il n'existe pas de version plus récente que celle installée, il ne fait rien.
- Lors d'une mise à jour, il lit le document de mise à jour propre à la version (le document de cette version, dans `docs/updates/`). On y trouve, pour les parties qui ont changé, leur « forme complète actuelle ». Le texte est rédigé de façon que, de quelque version que l'on parte, on arrive au même résultat. Les personnes qui installent l'outil pour la première fois ne lisent pas les documents de mise à jour, mais ce document et la spécification (`docs/RECIPE.md`).
- « Appliquer » une mise à jour signifie : relire le nouveau document, comparer les exigences qui ont changé avec son propre écran, et corriger ce qui manque et ce qui s'écarte. Pour les écrans qui disposent d'un écran de référence (`docs/reference/`), on compare avec le résultat obtenu et on corrige les écarts.
- L'application ou non d'une nouvelle version suit le traitement décidé lors des premiers réglages. Si l'automatisation a été acceptée, quelle que soit la façon dont les chiffres ont augmenté, la mise à jour est appliquée sans demande, et une fois terminée, vous êtes informé ainsi : « Mise à jour vers la version (numéro de version) effectuée. Voici ce qui a changé : (résumé). » Si l'automatisation n'a pas été choisie, lorsqu'une nouvelle version existe, votre Muse demande d'abord : « Une nouvelle version (numéro de version) est disponible. Voulez-vous l'appliquer ? », et ne l'applique qu'après votre accord. Pour une version refusée, il ne redemande pas une deuxième fois.
- Lorsque vous dites « Il y a une mise à jour ? » ou « Mets à jour », le déroulement est le même. Il vérifie la version sur-le-champ et avance selon la même procédure.

## En cas de difficulté

- Pour tout ce que vous ne comprenez pas, demandez à votre Muse.
- Si vous voulez arrêter, dites-le à votre Muse. Votre Muse rangera l'écran et les enregistrements qu'il contient.
