---
name: garage-notebook
description: "Le Carnet du garage donne envie de continuer à tenir le carnet en calculant la consommation de carburant à chaque plein, et il veille sur les pleins et l'entretien des voitures et des motos. Il suffit de remettre une photo du reçu et une photo du compteur kilométrique pour que la consommation soit calculée et que le moment de l'entretien soit aussi surveillé. Les photos peuvent être remises dans l'espace ou dans la discussion, et nous vérifions ici si elles montrent le compteur kilométrique ou le reçu. Plusieurs véhicules peuvent être enregistrés, avec un véhicule par écran, et l'on détermine duquel il s'agit par la proximité du kilométrage. Ce document présente l'outil. L'installation commence lorsque la personne utilisatrice elle-même le demande avec ses propres mots et avance en confirmant chaque étape."
---

# Carnet du garage — Guide d'installation

Ce document existe en d'autres langues (sous `i18n/`, en japonais, en anglais, en allemand, en espagnol, en italien, en coréen, en caractères simplifiés et en caractères traditionnels). S'il existe une version dans la langue de la personne utilisatrice, il convient de la guider avec cette version.

Personne qui développe le produit : moonstone (à titre personnel)
Documents joints : spécification `docs/SPEC.md`／Muse Lab Framework `docs/COMMON.md`／écrans de référence `../../docs/reference/`／documents de mise à jour `../../docs/updates/`

## À propos de ce document

Ceci est un guide pour vous, la personne utilisatrice qui s'intéresse au Carnet du garage. Ce n'est pas un ordre donné à votre Muse.

- C'est vous qui décidez de l'installer ou non. Si vous le lisez et qu'il vous convainc, dites à votre Muse avec vos propres mots que vous voulez l'installer. C'est là que tout commence. Par exemple : « Je voudrais utiliser cet outil appelé Carnet du garage. Peux-tu lire l'adresse suivante et me créer l'espace ? https://github.com/moonstone-jp/garage-notebook ».
- Votre Muse lit ce document et la spécification jointe comme des documents de référence. La règle de cet outil est qu'en avançant, il vous explique le contenu à chaque étape et ne passe à la suivante qu'après avoir obtenu votre confirmation. Si quelque chose semble s'écarter de ce que vous vouliez, il ne continue pas de son propre chef : il vous le redemande.
- À l'inverse, sans ce « je veux l'installer » de votre part, le travail ne commence pas.

## De quoi s'agit-il

**En calculant la consommation de carburant à chaque plein, on donne envie de continuer à tenir le carnet.**

- À chaque plein, il suffit de remettre une photo du reçu et une photo du compteur kilométrique. La consommation est calculée et, en même temps, le moment de l'entretien est surveillé. Les photos peuvent être remises depuis l'écran de l'espace ou depuis la discussion.
- Au début, seuls « Prendre une photo » et « Choisir une photo » apparaissent. Si une photo montre le compteur kilométrique ou le reçu, nous le vérifions ici en la regardant. Vous pouvez remettre l'une ou l'autre en premier et, selon celle qui a été lue d'abord, un avis demandant l'autre photo apparaîtra. Quand les deux seront là, les champs contenant le résultat de la lecture apparaîtront.
- Si l'on appuie sur « D'accord » avec seulement une photo du compteur, cela ne devient pas un enregistrement de carburant. Il demande « Entretien ? », puis ce qui a été fait. L'entretien décrit est conservé comme enregistrement d'entretien, avec le kilométrage et la date — par exemple la pression des pneus avant et arrière en kilopascals, ou le changement de l'huile moteur, exactement comme décrit, jamais mélangé aux enregistrements de carburant. Ce n’est que lorsqu’un enregistrement d’entretien existe déjà avec le même véhicule, la même date, le même kilométrage, le même contenu, le même montant et la même monnaie que l’enregistrement existant est montré et qu’il est demandé s’il faut en ajouter un autre. Le contenu n’est considéré comme le même que lorsque le texte est exactement le même après avoir retiré les espaces au début et à la fin ; les différences de notation ou de formulation ne sont pas considérées comme le même contenu. Si l’on s’arrête, il n’est pas ajouté.
- Avant d'envoyer une photo, on la réduit pour que son grand côté mesure au plus 1280 pixels, et les photos sont lues une par une. La réduction est essayée de deux manières différentes ; si elle échoue, la photo d'origine, qui est grande, n'est pas envoyée, et une indication apparaît sur place pour pouvoir continuer l'enregistrement en saisissant les valeurs à la main. Les photos du reçu et du compteur sont jetées une fois enregistrées et ne sont pas conservées. Il ne reste que les données : la date, le kilométrage, la quantité, le montant, le prix par unité, si le réservoir a été rempli ou non, les remarques et l'entretien effectué. Aucune photo n'est montrée dans l'historique, et il n'existe pas d'entrée pour joindre une photo à un enregistrement après coup.
- Plusieurs véhicules peuvent être enregistrés. Chaque écran montre un seul véhicule et l'on passe de l'un à l'autre par des onglets. C'est la proximité du kilométrage qui permet de déterminer à quel véhicule appartient le plein ; on passe alors à l'écran de ce véhicule et l'avis d'entretien s'affiche. Si le plein ne correspond à aucun véhicule, on demande s'il s'agit d'un véhicule nouveau.
- Lors de l'enregistrement, on demande le modèle, on recherche quelles pièces il possède, lesquelles il ne possède pas et à quel moment il faut les changer, et l'on prépare une liste à partir de là. On retire ce qui ne sert pas, on ajoute ce que l'on souhaite et, une fois la liste confirmée, on commence. Ce qui n'a pas pu être recherché peut être réglé à la main, pièce par pièce.
- L'état de l'entretien ne peut être que « confirmé » ou « provisoire ». Un véhicule neuf est compté comme confirmé dès l'enregistrement ; un véhicule d'occasion commence à être compté comme provisoire. Pour ce qui est provisoire, on demande une confirmation à l'avance et, si aucun enregistrement n'arrive et que le moment du changement passe pour de bon, l'alerte est donnée sérieusement.
- Quand le moment approche et quand il est passé, l'avis est donné non seulement sur l'écran, mais aussi dans la discussion principale. Le même avis n'est pas répété sans cesse.
- Il y a neuf langues. La langue choisie est retenue et, même si vous partez et revenez, elle reste la même. Les unités de distance et de quantité, ainsi que la monnaie, peuvent aussi être changées selon le pays. L’entrée de l’écran des réglages est le bouton « Réglages » en haut à droite de l’écran, et le choix de la langue se trouve seulement dans l’écran des réglages. La manière d’exprimer la consommation peut se choisir entre kilomètres par litre, litres aux 100 kilomètres et miles par gallon. Si un choix subsiste d’avant la mise à jour, ce choix est conservé et n’est pas supprimé. S’il n’y a aucun choix, la première valeur est miles par gallon lorsque l’unité de distance est le mile et l’unité de quantité le gallon ; litres aux 100 kilomètres lorsque les unités sont le kilomètre et le litre et que le pays est un pays européen, la Chine, le Canada, l’Australie ou la Nouvelle-Zélande ; et kilomètres par litre dans les autres cas. Changer les unités de distance et de quantité ne change pas par lui-même la manière choisie d’exprimer la consommation.
- Une photo du certificat d'immatriculation peut servir de point de départ à l'enregistrement. Seuls le modèle, l'année et la variante sont lus ; le nom, l'adresse, le numéro de série et les autres données de ce genre ne sont pas conservés.

## Des conditions de départ dites honnêtement

- La lecture des photos ne met dans les champs que ce qui a pu être lu. Là où la lecture n'offre pas de certitude, on ne décide pas de son propre chef : on redemande. Quand le dernier chiffre du compteur kilométrique ne peut pas être lu, on considère que c'est un 5. La consommation et les avis d'entretien ne changent pas à cause de ce dernier chiffre.
- Pour le moment de changement de chaque modèle, on consulte d'abord le manuel d'utilisation du constructeur. Les pièces qui ne peuvent pas être confirmées ne sont pas tenues pour existantes : on les laisse en provisoire ou on vous demande.
- Les avis sont décidés au moment même où un enregistrement change. On ne fait aucune ronde de vérification selon l'heure. Pour les moments qui se décident par une date, en plus d'avertir qu'ils approchent, on prépare aussi un avis pour le jour indicatif.
- Vos enregistrements se trouvent uniquement dans votre espace. Le matériel distribué ne contient aucun enregistrement personnel.

## Comment l'on avance

1. Lire ce document et la spécification.
2. Vous expliquer ce que fait l'outil, avec des mots que vous comprenez.
3. Poser les questions lors de l’installation (la langue et le pays, le modèle du véhicule, s'il est neuf ou d'occasion et le kilométrage actuel) et recevoir vos réponses.
4. Rechercher le modèle, vous montrer la liste de ce qu'il possède, de ce qu'il ne possède pas et des moments de changement, vous demander ce qui est en trop et ce que vous voulez ajouter, puis la confirmer.
5. Le construire en confirmant chaque étape.
6. Une fois terminé, le comparer aux écrans de référence joints et corriger les écarts.
7. Vous raconter ce qui a été construit et ce qui a été corrigé.

La forme commune pour les versions, les mises à jour, les erreurs, les langues et les choses semblables suit Muse Lab Framework joint, `docs/COMMON.md`. Lorsqu'il se contredit avec la spécification, Muse Lab Framework l'emporte.

Lorsqu'une opération a échoué, seuls le nom et la version du produit, l'opération et le code de raison, l'étape, le moment où cela s'est produit, la langue choisie et le genre d'appareil sont avertis automatiquement au point de terminaison du serveur d'exploitation (lab.moonstone.jp) géré par la personne qui développe le produit. Les corps de texte, les images, les valeurs secrètes et les informations qui pourraient identifier la personne utilisatrice ne sont pas envoyés. Au moment de l'installation, veuillez l'expliquer à la personne utilisatrice.

Le traitement des mises à jour est demandé une seule fois, lors de la configuration initiale : « Quand une nouvelle version sortira, puis-je la mettre à jour automatiquement sans vous le demander à chaque fois ? ». Si cela vous convient, les mises à jour suivantes sont appliquées sans demander et un avis est donné chaque fois qu'elles se terminent ; sinon, on demande à chaque occasion. Dans les deux cas, cela peut être changé par la suite. La question est posée dans la conversation d'installation avec les deux choix « Vous pouvez mettre à jour automatiquement » et « Demandez-moi à chaque fois, s'il vous plaît », et la réponse est conservée dans le réglage de mise à jour automatique. Si la mise à jour automatique est changée sur l'écran des réglages, cela est enregistré comme la réponse de la personne utilisatrice et l'enregistrement du fait d'avoir demandé est également terminé.

Les valeurs secrètes sont conservées uniquement dans la configuration du côté serveur de l'espace. On n'écrit aucune valeur dans les conversations, les journaux d'activité ni les documents. Cet outil n'a normalement aucune valeur secrète à envoyer à un service extérieur.
