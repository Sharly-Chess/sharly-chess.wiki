# Création d'un événement simple sur papi-web

> [!WARNING]
> Ce tutoriel n'est pas encore terminé, et les images doivent encore être toutes mises.


Dans ce tutoriel, je vais vous montrer comment créer et gérer un événement simpliste, à partir d'une installation minimale de papi-web.

> [!NOTE]
> Il est plus facile de dupliquer et d'éditer un événement déjà existant que de créer un événement de zéro.  
> Ici, je réponds à la demande de plusieurs utilisateur⋅ices qui n'ont pas compris comment créer leur évènement.

Pour avoir une installation minimale, lancez un des fichiers `server.bat`, `ffe.bat` ou `chessevent.bat`, et répondez non aux questions proposées sur l'éventuelle récupération d'une autre version, ainsi que la population des bases de données.
Ces bases de données correspondent à des événements ayant utilisé papi-web par le passé, ainsi que quelques bases de données minimales pour la duplication d'événements.
Elles feront l'objet d'une autre page de ce wiki.

Après le lancement du serveur (fichier `server.bat`), le navigateur se lance sur la page d'accueil de Papi-web.

![Page d'accueil de papi-web, montrant plusieurs lignes de texte : "Bienvenue dans Papi-web !", un tableau des adresses d'accès au serveur, un bouton bleu "Évènements (accès public)", un bouton rouge "Arbitrage (accès privé)", et une ligne de mentions légales](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil.png)

Pour aller sur la création de l'événement, il suffit d'aller dans la section "Arbitrage (accès privé)".

La section "Évènements (accès public)" vous permettra d'aller voir les événements que vous avez créés.

## Création d'un événement

Une fois à l'accueil de la section arbitrage, vous vous retrouvez face à la configuration de papi-web.
Cette page est la page par défaut quand aucun événement n'est disponible.

![Page de configuration de papi-web, montrant différentes bibliothèques utilisées par le logiciel et leur version, en haut une icône de maison, des onglets grisés "Évènements en cours", "Évènements à venir", "Évènements passés", "Archives", un onglet actif "Configuration Papi-web", ainsi que des boutons "1", "2", "3", "4" (actif), et le "6" est partiellement coupé. En dessous, un bouton "Créer un évènement"]( https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-arbitrage.png)

Pour continuer, cliquez sur le bouton "Créer un événement".

Cela ouvre une boite de dialogue vous demandant de remplir certaines informations pour l'événement.

![Boite de dialogue de création d'événement, en fond la page de configuration de papi-web. La boite dialogue est composée de plusieurs blocs de formulaire : un bloc "Propriétés" comprenant l'identifiant unique de l'événement, un bloc "Nom de l'événement", et un sélecteur de visibilité actuellement désactivé ; un deuxième bloc "Dates" contient les dates et heures de début et de fin de l'événement. Deux boutons sont placés en bas : à gauche un bouton bleu "Créer", et à droite un bouton gris "Annuler".](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-creation-evenement-vide.png)

> [!TIP]
> Pour remplir la case "identifiant" de toutes les boites de dialogue, je vous conseille de vous limiter aux lettres sans accent, chiffres, et symboles `-` et `_`.
> Cela pourrait vous éviter des désagréments lors de la création du fichier de base de données sur certaines plateformes.

Pensez également à rendre votre événement public, ou vos joueurs ne pourront pas rentrer leurs scores ! :wink:   
Même si vous ne remplissez pas les champs de date de début et de fin, vous pourrez toujours trouver votre événement.

Une fois cela fait, vous arriverez sur la page dans l'image ci-dessous.

![Page d'accueil de l'événement créé précédemment. En haut, une flèche vers la gauche et des onglets "tournoi-interne" (le seul actif), "Tournois", "Écrans", "Familles", "Écrans rotatifs", "Chronomètres", "ChessEvent", "Messages". Les onglets "ChessEvent" et "Messages", ainsi qu'une partie de l'onglet "Chronomètres" sont cachés par un bandeau vert indiquant "L'évènement [tournoi-interne] a été créé.". En dessous une ligne avec un cadenas ouvert vert, le nom de l'événement "Tournoi interne de Domloup", un bouton bleu "Éditer", un bouton bleu "Dupliquer", et un bouton rouge "Supprimer". Sous cette ligne, un tableau de personnalisation de l'événement](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-evenement.png)

Pour les besoins de notre événement, nous aurons simplement besoin d'aller dans les onglets "Tournois" et "Écrans".
Les autres onglets permettent de configurer des fonctionnalités plus avancées, qui feront l'objet d'un tutoriel dédié.

## Création d'un tournoi

Une fois sur l'onglet tournoi, vous pouvez voir la page vide, comme dans l'image.
![Page des tournois de l'événement "tournoi-interne", vide pour l'instant. En haut, une icône de fleche vers la gauche et des onglets "tournoi-interne", "Tournois" (le seul actif), "Écrans", "Familles", "Écrans rotatifs", "Chronomètres", "ChessEvent", "Messages", puis des boutons gris "1", "2", "3", un bouton bleu "4", et un bouton gris "6". En dessous, une ligne avec un cadenas vert ouvert, un texte "Tournoi interne de Domloup - Tournois", puis un bouton bleu contenant l'icône pour rafraichir le cadre, et un bouton bleu "Créer un tournoi". En dessous, une ligne de texte "Aucun tournoi."](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-tournois-vide.png)

Cliquer sur "Créer un tournoi" vous ouvre une boite de dialogue où vous devez insérer les informations essentielles.

![Boite de dialogue "Création de tournoi", qui contient plusieurs blocs de formulaire : "Propriétés" incluant un champ "Identifiant (unique)" et un champ "Nom" ; un bloc "Fichier Papi" comprenant un champ "Répertoire du fichier Papi", et un champ "Nom du fichier Papi (sans extension)" ; un bloc "Site fédéral" comprenant un champ "Numéro d'homologation FFE (facultatif)" et un champ "Mot de passe de connexion au site fédéral". En dessous, un bouton bleu "Créer" à gauche et un bouton gris "Annuler" à droite](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-creation-tournoi-vide.png)

Quelques boules papi sont distribuées avec papi-web, dans le dossier `papi/` de votre installation, aussi, j'ai décidé pour ce tutoriel d'utiliser un tournoi déjà existant.
Si vous souhaitez utiliser votre propre boule papi, vous pouvez définir le dossier où votre fichier papi est situé.
Le nom de fichier ne doit absolument pas inclure l'extension `.papi`, sinon papi-web ne trouvera pas votre fichier.
Si vous avez un tournoi homologué, rentrez le numéro d'homologation FFE et le mot de passe d'administration du tournoi.

Une fois que vous cliquez sur "Créer", un nouveau modal, plus grand, s'ouvre avec plus d'options. [Insérer modal-creation-tournoi-rempli-part1.png et modal-creation-tournoi-rempli-part2.png]
La majorité des options ne nous serviront pas, vous pouvez donc cliquer sur "Modifier" ou "Annuler".

Une fois que vous avez créé votre tournoi, vous devriez voir une carte avec votre tournoi.
> [!NOTE]
> Si vous suivez avec moi, désappariez la ronde 1 du fichier `minimal.papi` pour être au même niveau que moi par rapport à l'image suivante.

Insérer page-accueil-tournois-pleine.png]

Nous pouvons maintenant créer un écran de saisie.

## Création d'un écran de saisie

Allez dans l'onglet "Écrans", et vous trouverez la page vide [Insérer page-accueil-ecrans-vide.png]
Cliquez sur "Créer un écran", et vous verrez la boite de dialogue de la création d'écran [Insérer modal-creation-ecran-vide.png]

Sélectionnez "Saisie des résultats" dans le menu déroulant de type d'écran, assurez-vous que l'écran est public, et remplissez les informations essentielles.
Cliquez sur "Créer", et la boite de dialogue s'agrandit.
[Insérer modal-creation-ecran-rempli-part1.png et modal-creation-ecran-rempli-part2.png]

Dans notre cas minimal, je ne vais pas changer les paramètres, mais n'hésitez pas à le faire pour voir ce que font les options.

## Trouver l'écran

Pour voir l'écran que vous avez créé, il faut aller dans la section "Évènements (accès public)" que vous avez vu au début.
Vous pouvez dupliquer l'onglet, ou simplement revenir en arrière en utilisant la petite flèche en haut à gauche, puis l'icône de maison.
Attention à ne pas utiliser les boutons de votre navigateur web s'ils sont activés.

> [!IMPORTANT]
> En tant qu'administrateur de papi-web, vous avez un accès privilégié sur les événements.  
> En particulier, vous avez accès à une palette plus importante de résultats et la possibilité de modifier un résultat déjà entré.  
> Pour laisser vous joueur⋅euses saisir leurs résultats, cliquez sur le lien de la ligne "Depuis le réseau local (LAN/WAN)".  
> Je continuerai ce tutoriel avec les pouvoirs d'administration, les joueurs ont simplement moins d'informations au pointage, moins de résultats disponibles sur les écrans de saisie et n'ont pas la possibilité de supprimer un résultat déjà rentré.

Une fois sur la partie publique, vous pouvez voir votre événement sur la page d'accueil. [Insérer page-accueil-public.png]

En cliquant dessus, vous verrez l'écran que vous avez créé. [Insérer page-ecrans-public.png]

## Utilisation pendant le tournoi

### Pointage

Avant le début du tournoi, vous vous trouverez sur l'écran de pointage. [Insérer ecran-pointage.png]

En cliquant sur une ligne, vous aurez une boite de dialogue permettant de pointer un joueur. [Insérer modal-pointage.png]

Une fois qu'une joueuse est pointée, il est possible de la dépointer en cliquant à nouveau sur sa ligne. [Insérer modal-depointage.png]

Une fois le pointage terminé, toutes les joueuses non pointes seront mises forfait pour l'ensemble du tournoi, les autres seront disponibles pour l'appariement.

> [!CAUTION]
> Si vous ne laissez pas vos joueurs pointer eux-même, par exemple sur une tablette, n'affichez pas cet écran et ne pointez aucun joueur.  
> Si vous pointez un joueur, tous les autres seront considérés forfait, et vous devrez manuellement mettre un retour général à tout le monde.

### Saisie des résultats

Une fois que vous avez apparié la première ronde dans Papi, l'écran de pointage devient automatiquement un écran de saisie des résultats. [Insérer ecran-saisie.png]

Cliquez simplement sur une ligne pour ouvrir une boite de dialogue de saisie de résultat. [Insérer modal-resultat-vide.png]

Si vous ou vos joueurs avez fait une erreur, vous pouvez cliquer sur une ligne déjà remplie, et vous verrez une boite de dialogue légèrement différente. [Insérer modal-resultat-rempli.png]

Une fois que tous les résultats sont rentrés, tous les résultats seront disponibles dans Papi, et vous pourrez apparier la ronde suivante.
L'écran de saisie passera automatiquement à la ronde suivante, et ainsi de suite. 

> [!TIP]
> Papi ne rafraichit pas son affichage automatiquement, aussi vous devrez retourner à la ronde précédente `<` puis aller à la ronde suivante `>` , ou bien aller à la dernière ronde `>>`

## Fin de l'événement

Papi-web ne calcule pas les départages pour le moment, aussi, vous pouvez simplement sortir un classement ou une grille américaine depuis Papi et l'afficher.  
Nous souhaitons remédier à cela dans un futur proche, et également intégrer l'appariement dans papi-web.