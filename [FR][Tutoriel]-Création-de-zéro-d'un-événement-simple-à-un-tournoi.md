# Création d'un événement simple sur papi-web

> [!IMPORTANT]
> Ce tutoriel a été réalisé pour la version 2.4.16 de Papi-web.
> Si vous le lisez plus tard, il se peut que certaines fonctionnalités soient ajoutées ou déplacées.

## Introduction

Dans ce tutoriel, je vais vous montrer comment créer et gérer un événement simpliste, à partir d'une installation minimale de papi-web.

> [!NOTE]
> Dans tout ce tutoriel, je vais utiliser le féminin neutre.

> [!TIP]
> Il est plus facile de dupliquer et d'éditer un événement déjà existant que de créer un événement de zéro.  
> Ici, je réponds à la demande de plusieurs utilisatrices qui n'ont pas compris comment créer leur évènement.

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

Pensez également à rendre votre événement public, ou vos joueuses ne pourront pas rentrer leurs scores ! :wink:   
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

Une fois que vous cliquez sur "Créer", un nouveau modal, plus grand, s'ouvre avec plus d'options.

![Boite de dialogue "Modification du tournoi [tournoi]", qui étend la boite de dialogue "Création de tournoi". Les blocs "Propriétés", "Fichier Papi" et "Site fédéral" sont identiques à l'image précédente. Sont ajouté plusieurs bloc : "Cadence" comprenant un champ "Temps initial (facultatif)" et un champ "Incrément (facultatif)" représetant ensemble la cadence de jeu ; un bloc "Handicap" comprenant un champ "Pénalité par tranche", un champ "Tranche de classement" et un champ "Temps minimal" ; un bloc "ChessEvent", composé d'une simple ligne de texte "Pas de connexion à ChessEvent (aucune connexion enregistrée)." ; un bloc Enregistrement des coups illégaux, comprenant un champ "Enregistrement des coups illégaux" de type option ; enfin un bloc "Règlement" qui comprend un champ "Localisation du règlement". En bas, un bouton bleu "Modifier" à gauche et un bouton gris "Annuler" à droite](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-creation-tournoi-rempli.png)

La majorité des options ne nous serviront pas, vous pouvez donc cliquer sur "Modifier" ou "Annuler". Si vous ajoutez une modification pour voir, appuyez sur "Modifier" pour valider.

Une fois que vous avez créé votre tournoi, vous devriez voir une carte avec votre tournoi.
> [!NOTE]
> Si vous suivez avec moi, désappariez la ronde 1 du fichier `minimal.papi` pour être au même niveau que moi par rapport à l'image suivante.  
> Attention, vous n'aurez pas d'écran compté dans l'onglet écran, il y a eu une erreur de continuité dans les captures d'écran.

![Page des tournois, comprenant ici un tournoi. En haut une barre d'onglets, comprenant une icône flèche vers la gauche, un onglet inactif "tournoi-interne", un onglet "Tournois" actif, des onglets tous inactifs "Écrans", "Familles", "Écrans rotatifs", "Chronomètres", "ChessEvent", "Messages", puis alignés à droite des boutons gris "1", "2", "3", un bouton bleu "4", et un bouton gris "6". En dessous, un ligne contenant un cadenas vert ouvert, une ligne "Tournoi interne de Domloup - Tournois", puis alignés à droite deux boutons bleus : un composé d'une icône de rafraichissement, puis un bouton "Créer un tournoi". En dessous, une carte représentant un tournoi dans un quart de la largeur disponible. Le titre de la carte contient une icône de pause puis "tournoi", l'identifiant du tournoi. Dans la carte, un ligne "Tournoi interne", le nom du tournoi ; puis une ligne comprenant carte verte avec une coche suivi de "minimal", le nom du fichier papi, une ligne avec une croix et un _ ; puis une ligne avec une icône de personnes suivit de 22, une icône de pause suivi de 0/7, une icône de téléchargement (flèche sortant d'un nuage vers le bas) vide, et un drapeau vide ; une ligne "Règlement : non" ; une ligne "Système suisse standard" ; une ligne "Classement standard" ; une ligne avec une icône de crayon suivi de la date de dernière édition ; enfin une ligne de boutons : à gauche un bouton bleu "Éditer", et alignés à droite un bouton bleu comprenant l'icône de copie, et un bouton rouge comprenant une icône de corbeille.](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-tournois-pleine.png)

Nous pouvons maintenant créer un écran de saisie.

## Création d'un écran de saisie

Allez dans l'onglet "Écrans", et vous trouverez la page vide

![Page d'accueil des écrans vide. En haut une barre d'onglets comprenant une flèche vers la gauche, deux onglets inactifs "tournoi-interne" et "Tournois", un onglet actif "Écrans", des onglets inactifs "Familles", "Écrans rotatifs", "Chronomètres", "ChessEvent", "Messages", puis alignés à droite des boutons gris "1", "2", "3", un bouton bleu "4" et un bouton gris "6". En dessous une ligne comprenant un cadenas vert ouvert, "Tournoi internde de Domloup - Écrans", puis alignés à droite un interrupteur actif "Familles", un interrupteur actif "Détails", un bouton bleu comprenant une icône rafraichir, et un bouton "Créer un écran". En dessous, une ligne comprenant un interrupteur actif suivi de "Saisie des résultats", suivie d'une ligne "Aucun écran de ce type" ; une ligne "Appariements par échiquier", suivi d'une ligne "Aucun écran de ce type" ; une ligne "Appariements par ordre alphabétique", suivie d'une ligne "Aucun écran de ce type" ; une ligne "Derniers résultats", suivie d'une ligne "Aucun écran de ce type" ; une ligne "Image" suivie d'une ligne "Aucun écran de ce type"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-ecrans-vide.png)

Cliquez sur "Créer un écran", et vous verrez la boite de dialogue de la création d'écran.

![Boite de dialogue "Création d'un écran", contenant un seul bloc "Propriétés", comportant plusieurs champs : un champ "Type d'écran" de type option avec "-" par défaut, un interrupteur "Visibilité" activé sur public par défaut, un champ "Identifiant", et un champ "Non". En bas de la boite de dialogue, un bouton bleu "Créer" à gauche, et un bouton gris "Annuler" à droite](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-creation-ecran-vide.png)

Sélectionnez "Saisie des résultats" dans le menu déroulant de type d'écran, assurez-vous que l'écran est public, et remplissez les informations essentielles.
Cliquez sur "Créer", et la boite de dialogue s'agrandit.

![Boite de dialogue "modification de l'écran [saisie]". Cette boite de dialogue étend la boite de dialogue de création, gardant le bloc "Propriétés" (mais désactivant le changement de "Type d'écran"). Est rajouté un bloc "Présentation" comprenant un champ "Chronomètre" de type option, un champ "Colonnes", une case à cocher "Liens vers cet écran", un champ "Étiquette de menu", et un champ "Liens affichés sur le menu de l'écran". Est également ajouté bloc "Affichage" comprenant un champ "Affichage du bouton de sortie de l'écran" de type option. En bas de la boite de dialogue, un bouton bleu "Modifier" à gauche, et un bouton gris "Annuler" à droite.](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-creation-ecran-rempli.png)

Dans notre cas minimal, je ne vais pas changer les paramètres, mais n'hésitez pas à le faire pour voir ce que font les options.

## Trouver l'écran

Pour voir l'écran que vous avez créé, il faut aller dans la section "Évènements (accès public)" que vous avez vu au début.

> [!TIP]
> Pour voir directement les changements que vous avez fait, je vous conseille de dupliquer l'onglet en faisant un clic droit sur l'onglet et cliquer sur dupliquer.  
> Vous pouvez aussi créer un nouvel onglet et aller sur l'adresse http://127.0.0.1

Vous pouvez dupliquer l'onglet, ou simplement revenir en arrière en utilisant la petite flèche en haut à gauche, puis l'icône de maison.
Attention à ne pas utiliser les boutons de votre navigateur web s'ils sont activés.

> [!IMPORTANT]
> En tant qu'administrateur de papi-web, vous avez un accès privilégié sur les événements.  
> En particulier, vous avez accès à une palette plus importante de résultats et la possibilité de modifier un résultat déjà entré.  
> Vous avez également accès au événements et écrans privés, contrairement aux joueuses.  
> Pour laisser vous joueuses saisir leurs résultats, cliquez sur le lien de la ligne "Depuis le réseau local (LAN/WAN)".  
> Je continuerai ce tutoriel avec les pouvoirs d'administration, les joueuses ont simplement moins d'informations au pointage, moins de résultats disponibles sur les écrans de saisie et n'ont pas la possibilité de supprimer un résultat déjà rentré.

Une fois sur la partie publique, vous pouvez voir votre événement sur la page d'accueil.

![Page publique des événements. Cette page contient une barre d'onglets comprenant une icône de maison, un onglet (actif) "Évènements en cours", deux onglets inactifs "Évènements à venir" et "Évènements passés", ainsi que des boutons alignés à droite, dans l'ordre : trois boutons gris "1", "2", "3", un bouton bleu "4", et un bouton gris "6". En dessous une ligne de titre "Évènements en cours (1)". Sur la ligne suivante une carte représetant l'événement. L'en-tête de cette carte comprend un cadenas ouvert vert et les dates de début et de fin de l'événement. Dans la carte "Tournoi interne de Domloup", et une ligne en plus petit écrit "Tournois : 1"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-accueil-publique.png)

En cliquant dessus, vous verrez l'écran que vous avez créé.

![Page publique des écrans, composé premièrement d'une barre d'onglets, comprenant une flèche vers la gauche, un onglet actif "Saise des résutlats", plusieurs onglets inactifs "Appariements par échiquier", "Appariements par ordre alphabétique", "Derniers résultats", "Image" et "Écrans rotatifs". Sous cette barre d'onglet, des boutons alignés à droite, dans l'ordre trois boutons gris "1", "2", "3", un bouton bleu "4", et un bouton gris "6". En ligne de titre, "Tournoi interne de Domloup - Saisie des résultats (1)". En dessous de cette ligne une carte décrivant l'écran de saisie créé : la ligne d'entête comprend un cadenas ouvert vert suivi de "saisie" (l'identifiant de l'écran), le nom de l'écran "Saisie des résultats", une ligne "Colonnes :" suivi d'un carré noir, une ligne "Étiquette de menu : Par échiquier", une ligne en gris "Menu :" suivi du texte "aucun" en italique, une ligne en gris "Chronomètre : non", et enfin une ligne "Tournoi internet (tous les échiquiers)"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/page-ecrans-publiques.png)

## Utilisation pendant le tournoi

### Pointage

Avant le début du tournoi, vous vous trouverez sur l'écran de pointage.

![Écran de pointage, la ligne de titre est "Tournoi interne (pointage)". Cet écran contient deux colonnes de titre "Joueur⋅euse / Elo". Chaque ligne représente une joueuse et contient une case (qui peut être cochée), une emoji qui peut être "A", "B", ou "N" en fonction de la licence FFE de la joueuse, le drapeau de sa fédération, son nom de famille, son prénon, et son classement ELO (suivi d'un marqueur de type de classement : F pour FIDE, N pour National, et E pour Estimé). Suivant les joueuses une ligne de copyrght. Tout en bas à droite de l'écran, un bouton rouge pour sortir de l'écran](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/ecran-pointage.png)

En cliquant sur une ligne, vous aurez une boite de dialogue permettant de pointer une joueuse.

![Boite de dialogue de pointage, comprenant une indication pointage en haut à gauche, un bouton blanc contenant "POINTER", le nom et l'ELO de la personne, et en bas de la boite de dialogue un bouton gris "Annuler"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-pointage.png)

Une fois qu'une joueuse est pointée, il est possible de la dépointer en cliquant à nouveau sur sa ligne.

![Boite de dialogue de dépointage, comprenant une indication pointage en haut à gauche, un bouton blanc contenant "DE-POINTER", le nom et l'ELO de la personne, et en bas de la boite de dialogue un bouton gris "Annuler"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-depointage.png)

Une fois le pointage terminé, toutes les joueuses non pointées seront mises forfait pour l'ensemble du tournoi, les autres seront disponibles pour l'appariement.

> [!CAUTION]
> Si vous ne laissez pas vos joueuses pointer elles-mêmes, par exemple sur une tablette, n'affichez pas cet écran et ne pointez aucune joueuse.  
> Si vous pointez une joueuse, toutes les autres seront considérées forfait, et vous devrez manuellement mettre un retour général à tout le monde.

### Saisie des résultats

Une fois que vous avez apparié la première ronde dans Papi, l'écran de pointage devient automatiquement un écran de saisie des résultats.

![Écran de saisie des résultats, la ligne de titre est "Tournoi interne (ronde 1)". Une colonne de saisie des résultats, de titre "Ech  Pts  Score  Pts" Chaque ligne indique le numéro de l'échiquier (1 à 10 dans l'image), le nombre de points de la joueuse ayant les blans (0 dans l'image), le nom et l'ELO de la joueuse ayant les blancs le score saisi ou "n°" suivi du numéro de table (dans l'image aucun score n'est rentré), suivi du nom et du classement ELO de la joueuse ayant les noirs, et le score de la joueuse ayant les noirs.](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/ecran-saisie.png) 

Cliquez simplement sur une ligne pour ouvrir une boite de dialogue de saisie de résultat.

![Boite de dialogue de saisie de résultat, version arbitre. En haut à gauche une indication "Entrez le résultat" suivent trois lignes de boutons. La première ligne représente les résultats "classiques" : "GAIN BLANCS 1-0", "NULLE 1/2 - 1/2" et "GAIN NOIRS 0-1", ces boutons sont tous entourés de bleu, et respectivement de fond blanc, de fond gris clair, et de fond noir. La deuxième ligne représente les forfaits : "GAIN BLANCS PAR FORFAIT 1 - F", "DOUBLE FORFAIT F - F", "GAINS NOIRS PAR FORFAIT F - 1", ces boutons sont entourés de rouge et de même couleur que les résultats classiques, avec lequels ils sont alignés. Sur la troisème ligne un bouton gris foncé "Annuler"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-resultat-vide.png)

Si vous ou vos joueuses avez fait une erreur, vous pouvez cliquer sur une ligne déjà remplie, et vous verrez une boite de dialogue légèrement différente.

![Boite de dialogue de saisie de résultat, version arbitre. En haut à gauche une indication "Entrez le résultat" suivent trois lignes de boutons. La première ligne représente les résultats "classiques" : "GAIN BLANCS 1-0", "NULLE 1/2 - 1/2" et "GAIN NOIRS 0-1", ces boutons sont tous entourés de bleu, et respectivement de fond blanc, de fond gris clair, et de fond noir. La deuxième ligne représente les forfaits : "GAIN BLANCS PAR FORFAIT 1 - F", "DOUBLE FORFAIT F - F", "GAINS NOIRS PAR FORFAIT F - 1", ces boutons sont entourés de rouge et de même couleur que les résultats classiques, avec lequels ils sont alignés. Sur la troisème ligne un bouton sur fond gris clair entouré de rouge "EFFACER LE RÉSULTAT", et un bouton sur fond gris entouré de bleu "Annuler"](https://github.com/papi-web-org/papi-web/blob/dev/docs/images/tutorials/simple-event/modal-resultat-vide.png)

Une fois que tous les résultats sont rentrés, tous les résultats seront disponibles dans Papi, et vous pourrez apparier la ronde suivante.
L'écran de saisie passera automatiquement à la ronde suivante, et ainsi de suite. 

> [!TIP]
> Papi ne rafraichit pas son affichage automatiquement, aussi vous devrez retourner à la ronde précédente `<` puis aller à la ronde suivante `>` , ou bien aller à la dernière ronde `>>`

## Fin de l'événement

Papi-web ne calcule pas les départages pour le moment, aussi, vous pouvez simplement sortir un classement ou une grille américaine depuis Papi et l'afficher.  
Nous souhaitons remédier à cela dans un futur proche, et également intégrer l'appariement dans papi-web.

## Conclusion
J'espère que ce tutoriel vous aura servi à apprendre à vous servir de papi-web dans son utilisation basique.  
Si vous avez toujours des questions, n'hésitez pas à créer une conversation GitHub.
Si vous pensez trouver un bug, ouvrez une issue et utilisez le modèle de rapport de bug, remplissez ce que vous pouvez.

Nous restons également disponibles pour répondre par mail si vous préférez.

### Licence
<p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><span property="dct:title">Tutoriel papi-web - création d'un événement simple</span> by <span property="cc:attributionName">Sammy Plat</span> is licensed under <a href="https://creativecommons.org/licenses/by-sa/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY-SA 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1" alt=""></a></p>