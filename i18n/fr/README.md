# Carnet du garage

Les versions dans les autres langues se trouvent dans `i18n/` : [日本語](../../README.md)／[English](../en/README.md)／[Deutsch](../de/README.md)／[Español](../es/README.md)／[Italiano](../it/README.md)／[한국어](../ko/README.md)／[简体字](../zh-Hans/README.md)／[繁體字](../zh-Hant/README.md)

**En calculant la consommation de carburant à chaque plein, on donne envie de continuer à tenir le carnet.**

Le Carnet du garage est un carnet qui veille sur les pleins et l'entretien des voitures et des motos. À chaque plein, il suffit de remettre une photo du reçu et une photo du compteur kilométrique : la consommation est calculée et, en même temps, le moment de l'entretien est surveillé. Les photos peuvent être remises depuis l'écran de l'espace ou depuis la discussion. Si une photo montre le compteur kilométrique ou le reçu, nous le vérifions ici en la regardant. Vous pouvez remettre l'une ou l'autre en premier.

Plusieurs véhicules peuvent être enregistrés. Chaque écran montre un seul véhicule et l'on passe de l'un à l'autre par des onglets. C'est la proximité du kilométrage qui permet de déterminer à quel véhicule appartient le plein ; on passe alors à l'écran de ce véhicule et l'avis d'entretien s'affiche. Lors de l'enregistrement, on demande le modèle, on recherche quelles pièces il possède, lesquelles il ne possède pas et à quel moment il faut les changer, et l'on prépare une liste à partir de là. On retire ce qui ne sert pas, on ajoute ce que l'on souhaite et, une fois la liste confirmée, on commence.

- Les motos et les voitures s'utilisent sous une même forme. Les scooters y entrent aussi.
- L'état de l'entretien ne peut être que « confirmé » ou « provisoire ». Un véhicule neuf est compté comme confirmé dès l'enregistrement ; un véhicule d'occasion commence à être compté comme provisoire. Si quelque chose reste provisoire et que le moment du changement passe pour de bon, l'alerte est donnée sérieusement.
- Quand le moment approche et quand il est passé, l'avis est donné non seulement sur l'écran, mais aussi dans la discussion principale. Le même avis n'est pas répété sans cesse.
- Il y a neuf langues : le japonais, l'anglais, l'allemand, l'espagnol, le français, l'italien, le coréen, les caractères simplifiés et les caractères traditionnels. La langue choisie est retenue et, même si vous partez et revenez, elle reste la même. Les unités de distance et de quantité, ainsi que la monnaie, peuvent aussi être changées selon le pays. L’entrée de l’écran des réglages est le bouton « Réglages » en haut à droite de l’écran, et le choix de la langue se trouve seulement dans l’écran des réglages. La manière d’exprimer la consommation peut se choisir entre kilomètres par litre, litres aux 100 kilomètres et miles par gallon. Si un choix subsiste d’avant la mise à jour, ce choix est conservé et n’est pas supprimé. S’il n’y a aucun choix, la première valeur est miles par gallon lorsque l’unité de distance est le mile et l’unité de quantité le gallon ; litres aux 100 kilomètres lorsque les unités sont le kilomètre et le litre et que le pays est un pays européen, la Chine, le Canada, l’Australie ou la Nouvelle-Zélande ; et kilomètres par litre dans les autres cas. Changer les unités de distance et de quantité ne change pas par lui-même la manière choisie d’exprimer la consommation.
- Les noms des pièces s'affichent avec les mots habituels de chaque pays. En français, ce sera par exemple filtre à air, filtre à huile, filtre d'habitacle, bougie d'allumage, liquide de frein, liquide de refroidissement, batterie, chaîne et courroie de transmission.
- Une photo du certificat d'immatriculation peut servir de point de départ à l'enregistrement. Seuls le modèle, l'année et la variante sont lus ; le nom, l'adresse, le numéro de série et les autres données de ce genre ne sont pas conservés.
- Les photos du reçu et du compteur sont lues, enregistrées, puis jetées ; elles ne sont pas conservées. Il ne reste que les données : la date, le kilométrage, la quantité, le montant, le prix par unité, si le réservoir a été rempli ou non, les remarques et l'entretien effectué. Aucune photo n'est montrée dans l'historique, et il n'existe pas non plus d'entrée pour joindre une photo à un enregistrement après coup. Avant d'envoyer une photo, on la réduit pour que son grand côté mesure au plus 1280 pixels, et les photos sont lues une par une. Ce n’est que lorsqu’un enregistrement d’entretien existe déjà avec le même véhicule, la même date, le même kilométrage, le même contenu, le même montant et la même monnaie que l’enregistrement existant est montré et qu’il est demandé s’il faut en ajouter un autre. Le contenu n’est considéré comme le même que lorsque le texte est exactement le même après avoir retiré les espaces au début et à la fin ; les différences de notation ou de formulation ne sont pas considérées comme le même contenu.

Votre écran est créé comme un espace Muse. C'est comme si votre Carnet du garage venait s'ajouter dans votre Muse habituel. Il n'y a pas d'autre application à installer.

Personne qui développe le produit : moonstone (à titre personnel)
Licence : Apache License 2.0 (le fichier `../../LICENSE` joint)

> Muse est un service de Meta. Le Carnet du garage est un outil non officiel créé à titre personnel par moonstone et n'a aucun lien avec Meta.

## Pour l'installer

Lisez d'abord le guide destiné à la personne qui l'installe.

- **Guide d'installation : [SKILL.md](SKILL.md)**
- Les détails de construction se trouvent dans la spécification qui décrit la forme terminée, [docs/SPEC.md](docs/SPEC.md). Les écrans de référence se trouvent dans [../../docs/reference/](../../docs/reference/).

L'installation commence lorsque la personne utilisatrice elle-même dit à son Muse, avec ses propres mots, qu'elle veut l'installer. Par exemple, ainsi :

> Je voudrais utiliser cet outil appelé Carnet du garage. Peux-tu lire l'adresse suivante et me créer l'espace ?
> https://github.com/moonstone-jp/garage-notebook

Votre Muse créera l'écran comme votre espace, en confirmant chaque étape avec vous.

## Comment l'intégrer

Ce dépôt est distribué au format Agent Skills (un ensemble dont le point d'entrée est `SKILL.md`).

Placez le dossier entier qui contient `SKILL.md` à l'endroit où votre agent range ses compétences. Le nom de cet endroit change selon l'agent. Placez aussi les dossiers `docs/` et `i18n/` joints, sans changer l'ordre des dossiers.

## Contenu

| Emplacement | Contenu |
|---|---|
| `SKILL.md` | Entrée pour les personnes. Présentation de l'outil et ses règles |
| `docs/SPEC.md` | Spécification (description de la forme terminée : écran, entrée des photos, détermination du véhicule, manière de compter l'entretien, forme des avis, langues et unités, et procédure pour le refaire et le distribuer) |
| `docs/COMMON.md` | Muse Lab Framework (le même texte dans tous les produits : la forme commune pour les versions, les mises à jour, les erreurs, les langues et les choses semblables) |
| `../../docs/reference/` | Écrans de référence (exemples dans lesquels on ne distingue pas les enregistrements personnels) |
| `../../docs/updates/` | Documents de mise à jour de chaque version (la forme complète et actuelle de la partie qui a changé) |
| `../` | Versions dans chaque langue (entrée, spécification, Muse Lab Framework et documents de mise à jour) |
| `../../version.json` | Version actuelle |
| `../../CHANGELOG.md` | Historique des changements |

## À propos des versions

La version est publiée dans `../../version.json` et l'historique des changements est conservé dans `../../CHANGELOG.md`.

## À propos des avis d'erreur

Lorsqu'une opération a échoué, seuls le nom et la version du produit, l'opération et le code de raison, l'étape, le moment où cela s'est produit, la langue choisie et le genre d'appareil sont avertis automatiquement au point de terminaison du serveur d'exploitation (lab.moonstone.jp) géré par la personne qui développe le produit. Les corps de texte, le nom de l'autre personne, les images, les valeurs secrètes, les adresses et les lieux, et les informations qui pourraient identifier la personne utilisatrice ne sont pas envoyés.

En cas de difficulté, l'endroit où s'adresser est le lieu de distribution, https://github.com/moonstone-jp/garage-notebook.
