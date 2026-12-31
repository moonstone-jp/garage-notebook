# Carnet du garage — Spécification

Cette spécification décrit la forme terminée du Carnet du garage. Elle explique comment est l'écran, comment les photos sont reçues, comment le véhicule est déterminé, comment l'entretien est compté et comment les avis sont donnés. Les règles sont écrites comme des accords du genre « on fait ainsi ». Elles sont accompagnées de leur raison et d'exemples réussis et d'exemples décevants. La personne qui le construit doit le faire de manière à correspondre à cette forme terminée et, une fois le travail fini, le comparer aux écrans de référence et le corriger.

Le nom dans les neuf langues est le suivant : en japonais, 愛車手帳 ; en anglais, Garage Notebook ; en allemand, Garagen-Notizbuch ; en espagnol, Cuaderno del garaje ; en français, Carnet du garage ; en italien, Quaderno del garage ; en coréen, 차고 수첩 ; en caractères simplifiés, 车库手帐 ; et en caractères traditionnels, 車庫手帳.

La phrase de présentation « En calculant la consommation de carburant à chaque plein, on donne envie de continuer à tenir le carnet » ne s'écrit que dans les textes de publication. Elle ne s'écrit pas dans l'écran. L'écran doit être facile à regarder, sans trop expliquer, et pensé simplement.

## 1. Forme générale

- Les motos et les voitures s'utilisent sous une même forme. Les scooters entrent aussi dans cette même forme. On ne sépare pas une version pour les voitures et une version pour les motos.
- Plusieurs véhicules peuvent être enregistrés. Chaque écran montre un seul véhicule et l'on passe de l'un à l'autre par des onglets. Si les véhicules se multiplient et ne tiennent plus dans les onglets, on peut passer à une forme de sélection, mais l'on garde un véhicule par écran.
- Les couleurs de base de l'écran sont l'écru et le vert. Seule la couleur d'accent de chaque véhicule peut être ajustée à la couleur du constructeur ou à la couleur de la carrosserie. On ne teinte pas tout l'écran de la couleur du constructeur. L'accent ne s'applique qu'aux parties d'accent, comme le repère de l'onglet, le trait sous le kilométrage et le bouton des photos. Lors de l'enregistrement du véhicule, on peut choisir sa couleur.
- L'écran doit faire passer le sens par les titres, les chiffres et les photos. On n'aligne pas de textes explicatifs sur l'écran.
- Les chiffres et les barres ne sont fabriqués qu'à partir d'enregistrements réels. On ne met ni instruments qui bougent seulement en apparence, ni indications qui ne correspondent pas aux enregistrements.

Exemple réussi : un seul véhicule apparaît en grand sur chaque écran, avec le kilométrage, la consommation la plus récente, la consommation moyenne et le prochain entretien alignés, et en dessous, toujours au même endroit, le bouton des photos.
Exemple décevant : tous les véhicules apparaissent en petit sur un même écran, il y a beaucoup de texte explicatif et le bouton des photos change de place selon le véhicule.

## 2. Composition de l'écran

Sur l'écran de chaque véhicule, on montre ce qui suit :

- Les onglets des véhicules et l'entrée d'enregistrement « ＋Véhicule ».
- Le nom du véhicule, son type (voiture, moto ou scooter), s'il est neuf ou d'occasion et la date d'enregistrement.
- Le kilométrage en grand et, en dessous, le trait de la couleur d'accent.
- La consommation la plus récente, la consommation moyenne et le prochain entretien (le nom de la pièce et combien de kilomètres ou combien de jours il reste ; si le moment est déjà passé, de combien de kilomètres ou de combien de jours il est dépassé).
- Le nombre de pleins, la quantité totale, le montant total et la date du dernier plein.
- Les pièces dont le délai est dépassé sont montrées avec une bande d'une couleur bien visible. On montre le nom de la pièce, la distance ou les jours de dépassement et la valeur indicative.
- La liste d'entretien. Pour chaque pièce, on montre la distance ou les mois qui restent, si elle est provisoire ou confirmée et, si le moment est déjà passé, que c'est le cas.
- En dessous, on place un grand bouton pour les photos. Son texte est de la forme « Photo du reçu et du compteur kilométrique » et il est placé au même endroit sur l'écran de n'importe quel véhicule.
- Le choix de la langue est placé à la fois en haut de l'écran et dans la configuration.

La liste des enregistrements de pleins et la liste des enregistrements d'entretien peuvent aussi être vues depuis l'écran du même véhicule. Les enregistrements peuvent être corrigés et supprimés. Un plein qui ne remplit pas le réservoir peut être marqué comme tel, et sa quantité est reportée sur le plein suivant avec le réservoir rempli pour calculer la consommation.

## 3. Entrée des photos

Les photos peuvent être enregistrées depuis l'écran de l'espace ou depuis la discussion. Dans les deux cas, elles entrent dans le même enregistrement.

L'entrée des photos de l'écran suit ce déroulement :

1. Au début, on ne montre que « Prendre une photo » et « Choisir une photo ». Les champs du bas apparaissent quand le résultat de la lecture est connu.
2. Si une photo montre le compteur kilométrique ou le reçu, on le vérifie ici en regardant la photo. On ne fait pas choisir la personne utilisatrice.
3. On peut remettre l'une ou l'autre en premier. On n'impose pas d'ordre.
4. Si le compteur kilométrique est lu en premier, on affiche « Il ne manque plus que la photo du reçu de quand vous avez mis de l'essence ». Si le reçu est lu en premier, on affiche « Il ne manque plus que la photo du compteur kilométrique ».
5. Quand les deux sont là, on montre les champs contenant le résultat de la lecture. Les champs sont la date du plein, le kilométrage, la quantité mise, le montant, le prix par unité, le type de plein (si le réservoir a été rempli ou non) et les remarques. On ne remplit que ce qui a pu être lu, sous une forme que l'on peut corriger.
6. Même avec une seule photo, depuis « Enregistrer avec ceci seulement », on peut montrer dans les champs ce qui a pu être lu et l'enregistrer.
7. Si l'on appuie sur « D'accord » avec seulement une photo du compteur, ne pas en faire un enregistrement de carburant. Demander « Entretien ? », puis ce qui a été fait. Conserver l'entretien décrit comme enregistrement d'entretien, avec le kilométrage et la date. Par exemple la pression des pneus avant et arrière en kilopascals, ou le changement de l'huile moteur, exactement comme décrit ; si la pièce peut être identifiée, s'en servir pour recommencer son comptage. Ne jamais le mélanger aux enregistrements de carburant.
8. Là où la lecture n'offre pas de certitude, on ne décide pas de son propre chef : on redemande. Même si la lecture d'une des photos échoue, on conserve la valeur de l'autre.

Avant d'envoyer une photo, la réduire pour que son grand côté mesure au plus 1280 pixels. Lire les photos une par une. Essayer la réduction de deux manières différentes. Si les deux échouent, ne pas envoyer la photo d'origine, qui est grande ; montrer sur place une indication permettant de continuer l'enregistrement en saisissant les valeurs à la main. Même si une photo échoue, conserver les valeurs lues sur l'autre. Les photos du reçu et du compteur sont lues, enregistrées, puis jetées ; elles ne sont pas conservées. Il ne reste que les données : la date, le kilométrage, la quantité, le montant, le prix par unité, si le réservoir a été rempli ou non, les remarques et l'entretien effectué. En effet, si les photos étaient conservées, elles seraient toutes chargées à l'ouverture de l'écran, et le démarrage deviendrait lent.

Quand une photo arrive par la discussion, on suit le même déroulement : on vérifie si elle montre le compteur kilométrique ou le reçu, on demande celle qui manque et, quand les deux sont là, on confirme et l'on enregistre.

Exemple réussi : en remettant seulement deux photos, le véhicule est déterminé, la consommation apparaît et l'avis d'entretien sort sur l'écran de ce véhicule.
Exemple décevant : dès le début, il y a des champs de sélection « photo du reçu » et « photo du compteur kilométrique », tous les champs de saisie vides sont à la vue et la personne utilisatrice se charge du classement et de la saisie.

## 4. Détermination du véhicule

Quand une photo fait connaître le kilométrage, on détermine de quel véhicule il s'agit. Les signaux, du plus fort au plus faible, sont les suivants :

1. La proximité avec le kilométrage de l'enregistrement précédent et le caractère raisonnable de l'augmentation.
2. La taille de la quantité mise. Sur une moto, elle est petite ; sur une voiture, elle est grande.
3. L'aspect du compteur kilométrique.

Si les signaux concordent, on enregistre sur ce véhicule sans demander, on calcule la consommation, on passe à l'écran de ce véhicule et l'on montre l'avis d'entretien. On ne demande que lorsqu'il y a ambiguïté, par exemple quand deux voitures ont des kilométrages proches ou quand la photo ne peut pas être lue.

Si aucun véhicule ne correspond, on demande s'il s'agit d'un véhicule nouveau. Si c'est le cas, on demande son nom et l'on passe à l'enregistrement. On fait de même quand le modèle de la photo est différent de ceux déjà enregistrés.

Quand le dernier chiffre du compteur kilométrique est en train de tourner ou ne peut pas être lu, on considère que c'est un 5. Quand il peut être lu, on utilise le chiffre lu. Comme la consommation et les avis d'entretien ne changent pas à cause du dernier chiffre, on ne décide pas sans certitude.

## 5. Enregistrement du véhicule et recherche sur le modèle

Lors de l'enregistrement, une fois le modèle demandé, on recherche d'abord ce que ce modèle possède, ce qu'il ne possède pas et à quel moment il faut changer chaque chose. C'est le cœur de l'enregistrement.

- On consulte d'abord le manuel d'utilisation du constructeur. Si on ne le trouve pas, on vérifie à partir de la vente de pièces et des enregistrements d'entretien.
- Les pièces qui ne peuvent pas être confirmées ne sont pas tenues pour existantes : on les laisse en provisoire ou on demande à la personne utilisatrice. On n'applique pas telles quelles les valeurs d'une autre année ou d'une autre génération.
- On montre la liste recherchée à la personne utilisatrice et on lui demande « S'il y a quelque chose dont vous n'avez pas besoin, dites-le-moi. Si vous voulez ajouter quelque chose, je l'ajoute aussi, alors dites-le-moi » ; on la corrige et, une fois confirmée, on commence. La liste continue de grandir à partir des enregistrements d'entretien ; la première liste n'est pas la forme terminée.
- Quand le modèle ne peut pas être déterminé, les pièces peuvent être réglées à la main. On ne s'arrête pas parce que le modèle n'a pas pu être déterminé.
- Lors de l'enregistrement, on peut choisir la couleur d'accent de ce véhicule (la couleur du constructeur ou la couleur de la carrosserie).

Une photo du certificat d'immatriculation peut servir de point de départ à l'enregistrement. Seuls le modèle, l'année et la variante sont lus ; le nom, l'adresse, le numéro de série, le numéro d'immatriculation et les autres données de ce genre ne sont pas conservés. La photo elle-même n'est pas non plus conservée.

Exemple réussi : on demande le modèle, on fait la recherche et l'on montre la liste en disant « Ce modèle n'a pas de filtre à huile. Il a deux filtres à air », on demande ce qui est en trop et ce que l'on veut ajouter, puis on confirme.
Exemple décevant : on applique la même liste de pièces à tous les modèles et l'on compte le moment du changement même pour des pièces qui n'existent pas.

## 6. Manière de compter l'entretien (confirmé et provisoire)

L'état de l'entretien ne peut être que « confirmé » ou « provisoire ».

- Confirmé : on connaît la date et le kilométrage de l'entretien précédent.
- Provisoire : on ne les connaît pas, et l'on compte à partir du moment de l'enregistrement.

Sur un véhicule neuf, toutes les pièces sont comptées comme confirmées à partir du moment de la livraison. Sur un véhicule d'occasion, on commence à compter en provisoire à partir du moment de l'enregistrement. On ne fait pas comme si l'entretien venait d'être fait. Le compte commence toujours en arrière-plan. On ne fait pas une forme dans laquelle, si l'entretien n'est pas fait, aucun avis ne sort même après des dizaines de milliers de kilomètres.

- Pour ce qui est provisoire, quand le moment approche, on demande une confirmation à l'avance. Si l'on reçoit un enregistrement d'entretien ou une photo, seule cette pièce passe en confirmé.
- Si quelque chose reste provisoire et que le moment du changement passe pour de bon, l'alerte est donnée sérieusement. On ne laisse pas passer en silence.
- Pour ce qui est confirmé aussi, on avertit quand le moment approche et l'on avertit fortement quand il est passé. Plus la distance de dépassement grandit, plus les mots se renforcent.
- Quand on saisit un enregistrement d'entretien, on demande une photo du compteur kilométrique de ce moment. Ainsi, les pièces provisoires d'un véhicule d'occasion passent en confirmé à chaque enregistrement.
- Le moment du changement est décidé par ce qui arrive en premier : la distance ou la période.

Voici quelques exemples de pièces. Celles qui sont communes aux voitures et aux motos sont l'huile moteur, le filtre à huile, le liquide de refroidissement, le liquide de frein, le filtre à air, la bougie d'allumage, les pneus et la batterie. Celles qui sont propres à la voiture sont l'huile de boîte de vitesses, le filtre d'habitacle et l'huile de différentiel, entre autres. Celles qui sont propres à la moto sont la chaîne et la courroie de transmission, entre autres. Selon le modèle, celles qui existent, celles qui n'existent pas et les moments de changement diffèrent. On en décide par la recherche du chapitre 5.

Les pneus sont conservés séparément en pneus avant et pneus arrière, parce que sur un scooter l'arrière s'use plus vite et que sur une voiture on les change de place. On décide d'après la profondeur de sculpture qui reste, les années d'utilisation et la distance. Une photo de la semaine et de l'année de fabrication sur le flanc du pneu et de la sculpture est utile. La vérification de la pression des pneus est rappelée au moment du plein, parce que la pression baisse chaque mois et qu'elle joue aussi sur la consommation.

## 7. Avis dans la discussion principale

Quand le moment arrive, l'avis est donné non seulement sur l'écran, mais aussi dans la discussion principale.

- Les rondes de vérification de l'espace sont absolument interdites. On ne fait pas une forme qui irait voir, selon l'heure, les saisies ou l'état à l'intérieur de l'espace. Les avis se font en réveillant le travail depuis le côté serveur de l'espace au moment de l'opération. On décide au moment même où un enregistrement change : à l'ajout d'un enregistrement de plein, à l'ajout d'un enregistrement d'entretien, à l'enregistrement d'un véhicule, quand la lecture d'une photo fait connaître le kilométrage, et dans les cas de ce genre.
- Il y a trois étapes d'avis : quand le moment approche (à 500 kilomètres ou moins de la valeur indicative, ou à 30 jours ou moins), quand le moment est déjà passé et l'alerte sérieuse quand quelque chose reste provisoire et que le moment est déjà passé.
- Pour ce qui est provisoire, quand le moment approche, on avertit sous la forme d'une demande de confirmation. Si aucun enregistrement n'arrive et que le moment du changement passe pour de bon, l'alerte est donnée sérieusement.
- Avec le même véhicule, la même pièce, la même étape et la même valeur indicative, on n'avertit pas sans cesse. L'enregistrement de ce qui a déjà été signalé est conservé du côté serveur et c'est avec cela que l'on décide. Quand un enregistrement d'entretien entre et que la valeur indicative passe à la suivante, on avertit de nouveau avec la nouvelle valeur.
- Le destinataire de l'avis est la discussion principale de cette personne. On ne construit pas en fixant l'identifiant d'une personne précise. On le conserve comme réglage ou l'on transmet le destinataire au travail que l'on réveille.
- Le texte de l'avis comprend le nom du véhicule, le nom de la pièce, combien de kilomètres ou combien de jours il reste (ou, si le moment est déjà passé, de combien de kilomètres ou de combien de jours il est dépassé) et si c'est provisoire ou confirmé. On n'utilise pas d'abréviations. Les noms des pièces sont montrés avec des mots habituels.
- Pour les pièces dont le moment se décide par une date, en plus d'avertir au moment de l'opération qu'il approche, le travail réveillé prépare aussi un avis pour le jour indicatif, de manière à pouvoir avertir ce jour-là. On n'en fait pas une ronde de vérification.

Exemple réussi : on avertit une fois « L'huile moteur de ton scooter a dépassé de 120 kilomètres le moment du changement. La valeur indicative était de 12 000 kilomètres » et l'on ne répète pas avant que l'étape change.
Exemple décevant : envoyer le même avis chaque fois que l'écran est ouvert, ou le recueillir par une ronde de vérification selon l'heure.

## 8. Langues, unités et monnaie

- Il y a neuf langues : le japonais, l'anglais, l'allemand, l'espagnol, le français, l'italien, le coréen, les caractères simplifiés et les caractères traditionnels. Les noms sont ceux du début.
- La langue choisie est retenue du côté serveur. Même si vous partez et revenez, même si vous rouvrez ou même si vous utilisez un autre appareil, elle reste la même.
- Les noms des pièces sont montrés avec les mots habituels de chaque pays. En français, ce sont filtre à air, filtre à huile, filtre d'habitacle, bougie d'allumage, liquide de frein, liquide de refroidissement, batterie, chaîne et courroie de transmission. On ne les remplace pas par des expressions inventées. On n'utilise pas d'abréviations.
- La manière d'écrire les dates et les chiffres s'ajuste à chaque pays. Les remarques écrites par la personne utilisatrice sont conservées telles qu'elles sont écrites.
- Les unités de distance et de quantité (kilomètres ou miles, litres ou gallons) et le symbole de la monnaie peuvent être changés selon le pays. Les valeurs conservées sont unifiées en kilomètres et en litres, et changées au moment de l'affichage.
- La manière d'exprimer la consommation s'ajuste à la forme de chaque pays, par exemple en kilomètres par litre, en litres aux 100 kilomètres ou en miles par gallon.
- Les notes de lecture des photos et la liste de pièces recherchée pour le modèle sont aussi montrées dans la langue choisie.
- Les documents de chaque langue sont écrits avec le même détail et la même qualité. On ne traduit pas tels quels les exemples du japonais ; on tient aussi compte des expressions propres à chaque pays.

## 9. Enregistrements et calculs

- Un enregistrement de plein conserve la date, le kilométrage, la quantité, le montant, le prix par unité, si le réservoir a été rempli ou non, et les remarques. Il ne comprend pas les photos du reçu et du compteur kilométrique : une fois lue et enregistrée, la photo est jetée et n'est pas conservée, et il ne reste que ces données.
- La consommation est calculée sur les tronçons entre pleins avec le réservoir rempli. La quantité d'un plein qui ne remplit pas le réservoir est reportée sur le plein suivant avec le réservoir rempli.
- Un enregistrement d'entretien conserve la date, le kilométrage, le contenu et le montant. Il ne comprend pas de photo du compteur ni rien de ce genre : une fois lue et enregistrée, la photo est jetée et n'est pas conservée. Un enregistrement qui désigne une pièce rend confirmé l'avis de cette pièce et recommence le compte à partir de cet enregistrement.
- Aucune photo n'est montrée dans l'historique, et il n'existe pas d'entrée pour joindre une photo à un enregistrement après coup. Quand une mise à jour amène une installation existante à cette forme, les photos déjà conservées à l'intérieur sont supprimées. Les enregistrements eux-mêmes ne sont pas supprimés.
- Les enregistrements peuvent être corrigés et supprimés. Quand on supprime un véhicule, avant de l'effacer, on montre clairement que les enregistrements de ce véhicule disparaissent aussi.
- Les matériaux d'essai, comme les enregistrements d'essai, ne sont pas laissés dans l'usage réel. Quand la vérification se termine, on les efface sur le moment.
- Les enregistrements personnels ne sont conservés qu'à l'intérieur de l'espace de cette personne. Le matériel distribué ne contient ni enregistrements personnels, ni valeurs secrètes, ni matériaux d'essai.

## 10. Manière de le construire et confirmation par étapes

La manière d'avancer de la personne qui le construit est la suivante :

1. Lire les documents.
2. Expliquer à la personne utilisatrice ce que fait l'outil, avec des mots qu'elle comprend.
3. Lui demander d'abord ce qu'il faut savoir (la langue et le pays, le modèle du véhicule, s'il est neuf ou d'occasion et le kilométrage actuel) et recevoir ses réponses.
4. Rechercher le modèle, lui montrer la liste, lui demander ce qui est en trop et ce qu'elle veut ajouter, puis la confirmer.
5. Le construire en confirmant chaque étape.
6. Une fois terminé, le comparer aux écrans de référence joints et corriger les écarts.
7. Raconter à la personne utilisatrice ce qui a été construit et ce qui a été corrigé.

Le traitement des mises à jour est demandé une seule fois, lors de la configuration initiale : « Quand une nouvelle version sortira, puis-je la mettre à jour automatiquement sans vous le demander à chaque fois ? ». Si cela lui convient, les mises à jour suivantes sont appliquées sans demander et un avis est donné chaque fois qu'elles se terminent ; sinon, on demande à chaque occasion. Dans les deux cas, cela peut être changé par la suite.

Les valeurs secrètes sont conservées uniquement dans la configuration du côté serveur de l'écran construit. On n'écrit aucune valeur dans les conversations, les journaux d'activité ni les documents. Les mécanismes automatiques sont écrits ouvertement, sans cacher leurs conditions, sous une forme que la personne utilisatrice peut changer.

Quand on ne peut pas construire la chose véritable, on ne s'en tire pas avec autre chose qui fait semblant de fonctionner. On s'arrête et l'on consulte.

## 11. À propos des écrans de référence

Les écrans de référence se trouvent dans `../../../docs/reference/`. Ce sont des exemples dans lesquels on ne distingue pas les enregistrements personnels. Ils servent à comparer la disposition de l'écran, les couleurs, l'endroit du bouton des photos et la forme de l'entrée des photos. Les chiffres et les noms de véhicules sont des exemples, pas des enregistrements réels.

Règle d'agrandissement et de réduction : la disposition d'un véhicule par écran ne se casse ni sur un téléphone intelligent ni sur un écran large. On garde le rapport de position entre les onglets, le kilométrage, la consommation, le prochain entretien et le bouton des photos. Le bouton des photos est placé en bas, au même endroit.

## 12. Le chapitre commun et les valeurs propres à ce produit

Ce produit suit le chapitre commun (`COMMON.md`, version 1.1.11).
La version du cadre qu'il suit est 1.1.11.
Lorsque le chapitre commun et cette spécification se contredisent, le
chapitre commun l'emporte. La forme commune pour les versions, la
vérification de la version et la mise à jour, les erreurs et le journal
d'activité, les avis d'erreur automatiques, les langues,
l'installation, les données, l'écran et la comparaison suit le chapitre
commun. On n'écrit ici que les valeurs propres à ce produit.

| Valeur | Valeur pour le Carnet du garage |
|---|---|
| Nom du produit (pour les codes) | `garage_notebook` |
| Adresse du lieu de distribution | https://github.com/moonstone-jp/garage-notebook |
| Endroit où la version est vérifiée | Le fichier `version.json` du lieu de distribution (https://raw.githubusercontent.com/moonstone-jp/garage-notebook/main/version.json). La version minimale prise en charge et les avis importants se reçoivent dans l'avis du serveur d'exploitation (le nom du produit est `garage_notebook`) |
| Le cœur du produit | Faire savoir quand l'entretien arrive à échéance. Le calcul de la consommation de carburant est la motivation pour tenir le carnet, et ce n'est pas le cœur |
| Ce que l'on demande d'abord | La langue et le pays, le modèle du véhicule, s'il est neuf ou d'occasion et le kilométrage actuel. On demande une seule fois si la mise à jour est automatique, comme dans le chapitre commun |
| Ce qui est ajouté à l'écran des réglages | La langue, les unités de distance et de quantité, et la monnaie. Les éléments de base du chapitre commun (mise à jour automatique, vérification de la version à la main, réglage pour arrêter les avis d'erreur, copie des informations de diagnostic et affichage de la version) se placent tels quels |
| Forme des données, limite supérieure de conservation, manière de les retirer, manière de cesser l'utilisation | Chapitre 13 |
| Rondes qui vont regarder à l'extérieur | Aucune. La version et l'avis ne se vérifient qu'à l'ouverture de l'espace et lors d'une vérification à la main |
| Le journal d'activité est-il montré à l'écran | Il ne se montre pas. On ne crée pas d'écran pour lui |

La version s'affiche au bas de l'écran des réglages. Pendant la mise à
jour, on n'affiche à l'écran que « Mise à jour en cours ». Le texte à
l'écran en cas d'échec est uniquement « Une erreur s'est produite »
(dans chaque langue), et la raison et les dispositions internes ne
s'affichent pas à l'écran. Les avis d'erreur s'envoient automatiquement
au point de réception commun, comme dans le chapitre commun, et leur
envoi s'écrit aussi dans les indications de l'entrée. Un réglage pour
les arrêter se place sur l'écran des réglages et, par défaut, on les
envoie.

## 13. Conservation des données, retrait et fin de l'utilisation

- Les enregistrements de pleins, les enregistrements d'entretien, les
  inscriptions de véhicules, les réglages et le choix de la langue sont
  conservés dans l'espace de la personne propriétaire, et l'on ne met
  aucune limite supérieure au nombre de lignes.
- La limite supérieure du journal d'activité est de 500 lignes. Au-delà,
  on supprime en partant des plus anciennes et l'on ne supprime pas les
  enregistrements non terminés.
- Les photos sont lues, enregistrées, puis jetées sans être conservées
  (chapitres 3 et 9).
- Manière de retirer les données : aucune. La liste des enregistrements
  peut se voir à l'écran, mais on ne place aucune entrée pour la retirer
  sous forme de fichier.
- Lorsque l'utilisation cesse : supprimer l'espace supprime les
  véhicules, les enregistrements, les réglages et le journal d'activité.
  Les avis d'erreur envoyés au serveur d'exploitation ne restent que
  pendant la durée de conservation (90 jours) et se suppriment ensuite.
  Annulation d'une inscription : aucune (il n'y a pas d'inscription
  auprès de l'extérieur).

## 14. Liste des opérations (codes de raison, étapes, conditions de réussite, limites supérieures du temps d'attente)

Les codes communs suivent le tableau du chapitre commun, avec le nom du
produit `garage_notebook` placé au début. Les opérations propres à ce
produit sont les suivantes. On ne parle de réussite qu'après avoir
confirmé la réponse.

| Opération | Code de raison (en cas d'échec) | Étape | Condition de réussite | Limite supérieure du temps d'attente | Peut-elle s'annuler |
|---|---|---|---|---|---|
| Réduire une photo | `garage_notebook.photo_read.shrink_failed` | `shrink` | On a obtenu une photo dont le côté le plus long fait au plus 1280 pixels | 30 secondes | Elle peut s'annuler |
| Lire une photo | `garage_notebook.photo_read.unreadable` | `read` | Les valeurs lues sont entrées dans les champs. Lorsqu'elles ne peuvent pas se lire, on redemande à la personne utilisatrice | 120 secondes | Elle peut s'annuler |
| Conserver un enregistrement | `garage_notebook.record_save.save_failed` | `save` | On relit l'enregistrement conservé et les mêmes valeurs reviennent | 30 secondes | Elle peut s'annuler (on peut le corriger et le supprimer) |
| Rechercher le modèle | `garage_notebook.vehicle_register.research_failed` | `research` | La liste des pièces a été montrée à la personne propriétaire. Une pièce que l'on ne peut pas rechercher se laisse en provisoire ou se demande à la personne propriétaire | 300 secondes | Elle peut s'annuler |
| Avertir la discussion principale | `garage_notebook.maintenance_notify.send_failed` | `send` | On a confirmé dans la réponse que l'avis est arrivé | 60 secondes | Elle ne peut pas s'annuler. Elle ne se dédouble pas pour le même véhicule, la même pièce, la même étape et la même valeur indicative |

## 15. Tableau des conditions d'acceptation

| Numéro | Point de départ | Opération | Résultat attendu |
|---|---|---|---|
| 1 | Un véhicule est inscrit | Remettre les photos du reçu et du compteur kilométrique | Le véhicule est déterminé, la consommation apparaît et l'écran passe à ce véhicule |
| 2 | Un véhicule est inscrit | Appuyer sur « D'accord » avec seulement une photo du compteur kilométrique | On demande « Entretien ? » et la réponse reste dans l'enregistrement d'entretien |
| 3 | Un enregistrement est conservé | Rouvrir l'écran | Aucune photo ne s'affiche et seules les données de l'enregistrement restent |
| 4 | Un nouveau véhicule | Donner le modèle et l'inscrire | La liste des pièces est montrée et l'on demande ce qui est en trop et ce que l'on veut ajouter avant de la confirmer |
| 5 | Un véhicule d'occasion | L'inscrire | Les pièces commencent à se compter en provisoire et ne sont pas traitées comme confirmées |
| 6 | Il y a un enregistrement dont le moment d'entretien approche | Ajouter un enregistrement de plein | La discussion principale est avertie une seule fois et cela ne se répète pas |
| 7 | Six heures au moins depuis la dernière vérification de la version | Ouvrir l'espace | Le fichier `version.json` du lieu de distribution et l'avis du serveur d'exploitation sont vérifiés |
| 8 | Moins de six heures depuis la dernière vérification de la version | Ouvrir l'espace | La vérification à l'ouverture ne se fait pas |
| 9 | L'écran des réglages est ouvert | Vérifier la version à la main | L'un de ces textes apparaît : « Il n'y a pas de nouvelle version », « La version telle et telle est disponible » et « La vérification n'a pas pu se faire » |
| 10 | L'écran des réglages est ouvert | Regarder le bas de l'écran | La version actuelle s'affiche |
| 11 | Des conditions dans lesquelles une opération échoue | Effectuer cette opération | Seul « Une erreur s'est produite » apparaît à l'écran, le code et l'étape restent dans le journal d'activité et un avis s'envoie au point de réception commun |
| 12 | Le réglage pour arrêter les avis d'erreur est activé | Une opération échoue | Aucun avis ne s'envoie et aucun avis en attente d'envoi ne reste |
| 13 | L'une quelconque des neuf langues | Ouvrir l'écran | Il s'affiche dans cette langue et la langue choisie est retenue |
| 14 | Une mise à jour est terminée | Ouvrir l'écran | Les données, les réglages et la langue restent et la version affichée est la nouvelle version |
