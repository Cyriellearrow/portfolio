Application MediaTek86 : gestion du personnel

Application de bureau en C# (Windows Forms), écrite sous Visual Studio Community 2026, avec une base MySQL.

Important : si une erreur d'accès à la base apparaît à l'exécution :

Error: 0 : Retrieval of the RSA public key is not enabled for insecure connections.

ajoutez le paramètre AllowPublicKeyRetrieval=True; dans la chaîne de connexion. Celle-ci se trouve dans la classe Access (paquetage dal).

Présentation de l'application
Contexte

InfoTech Services 86 (ITS 86) est une Entreprise de Services Numériques (ESN). Elle a remporté le marché de la gestion du parc informatique et de l'informatisation de plusieurs activités du réseau des médiathèques de la Vienne, MediaTek86.

Dans chaque médiathèque, plusieurs services emploient du personnel : le service administratif, la médiation culturelle et le service prêt.

But de l'application

Le responsable du personnel veut un petit utilitaire pour gérer le personnel des médiathèques et suivre ses absences. Un seul type d'utilisateur est prévu : le responsable, qui doit d'abord s'authentifier. Sans connexion, aucune fonctionnalité n'est accessible.

Structure de la base de données

La base est au format MySQL (moteur InnoDB). Elle contient 5 tables :

Table	Contenu
service	Les services (administratif, médiation culturelle, prêt). Contenu non modifié par l'application.
motif	Les motifs d'absence (vacances, maladie, motif familial, congé parental). Contenu non modifié par l'application.
personnel	Le personnel : idpersonnel, nom, prenom, tel, mail, idservice.
absence	Les absences : idpersonnel, datedebut, datefin, idmotif. Clé primaire : (idpersonnel, datedebut).
responsable	Une seule ligne : login et pwd, ce dernier haché avec SHA2(..., 256).

Les absences d'un personnel sont supprimées avec lui (ON DELETE CASCADE sur la clé étrangère idpersonnel de la table absence).

[À COMPLÉTER] Ajouter ici l'image du MCD (export Looping) :
![MCD](lien_vers_l_image)

Interface et fonctionnalités

Trois fenêtres :

Authentification : saisie du login et du mot de passe du responsable.
Gestion du personnel : liste du personnel, ajout, modification, suppression, accès aux absences d'un personnel.
Gestion des absences : liste des absences d'un personnel, ajout, modification, suppression.

[À COMPLÉTER] Ajouter les captures d'écran des 3 fenêtres :
![Authentification](lien) ![Personnel](lien) ![Absences](lien)

Fonctionnalités :

se connecter (login et mot de passe vérifiés dans la base, le mot de passe étant haché côté MySQL) ;
afficher la liste du personnel (nom, prénom, tel, mail, service) ;
ajouter un personnel ;
modifier un personnel (avec confirmation) ;
supprimer un personnel (avec confirmation, ses absences sont supprimées avec lui) ;
afficher les absences d'un personnel, de la plus récente à la plus ancienne ;
ajouter une absence (date de début, date de fin, motif) ;
modifier une absence (avec confirmation) ;
supprimer une absence (avec confirmation).

Contrôles effectués :

tous les champs doivent être remplis ;
la date de fin d'une absence ne peut pas précéder la date de début ;
une absence ne peut pas être enregistrée sur un créneau où une absence est déjà programmée pour ce personnel ;
en cas d'erreur de connexion, une alerte s'affiche.
Diagramme de paquetage

L'application suit le pattern MVC.

[À COMPLÉTER] Ajouter l'image du diagramme de paquetage :
![Diagramme de paquetage](lien_vers_l_image)

Explications sur les couches supplémentaires

Deux paquetages s'ajoutent au MVC classique :

bddmanager : contient la classe BddManager, qui accède à la base MySQL et exécute les requêtes. C'est une classe indépendante, réutilisable.
dal (Data Access Layer) : répond aux demandes du paquetage controller et passe par bddmanager pour exécuter les requêtes.

Cette architecture isole la connexion (bddmanager) du reste de l'application. Le contrôleur ne sait pas d'où viennent les données. Changer de SGBDR ne demanderait de modifier que la classe BddManager.

Présentation du cheminement

L'application démarre sur la vue d'authentification. Chaque vue crée une instance du contrôleur qui lui est dédié et lui demande les données dont elle a besoin (affichage ou demandes de modification). Le contrôleur appelle les classes de la couche dal, qui contiennent les requêtes SQL et sollicitent BddManager pour les exécuter. Les classes du paquetage model correspondent aux tables de la base : Responsable, Personnel, Service, Absence et Motif. Elles ne contiennent que la structure des données (propriétés, constructeurs).

Étapes de construction

Les différents commits montrent la création de l'application étape par étape.

- « Ajouter .gitattributes et .gitignore » et « Ajoutez des fichiers projet. » : mise en place du dépôt et du projet.
- « Creatio des Vue personnel, anthentification et Absence » : création des vues.
- « 1. Se connecter Comparer le login et le mot de passe haché, puis afficher les personnels » : authentification et liste du personnel.
- « Ajout de toutes les fonctionalisté restante et clean des annotations » : fonctionnalités restantes.
- « Mise a jour amélioration et fin des annotations + fixe probleme de déclaration dans les frm+ update de la documentation » : corrections et mise à jour de la documentation.

Documentation
Documentation technique : fichier chm intégré au dépôt (`MediaTek86.Documentation/Help/MediaTek86.Documentation.chm`).
Documentation utilisateur : vidéo de démonstration de 5 minutes [À COMPLÉTER : lien].
Installation

On peut tester l'application étape par étape (commit par commit) ou directement dans sa version finale.

Prérequis
Un SGBDR MySQL (par exemple en installant WampServer ou un logiciel équivalent).
De préférence un IDE pour manipuler le code (cette application a été réalisée sous Visual Studio Community 2026).
Le paquet NuGet MySql.Data (restauré automatiquement à l'ouverture du projet).
Mise en place de la base de données
Ouvrir phpMyAdmin (ou un client MySQL).
Exécuter le script [À COMPLÉTER : nom du fichier .sql, à la racine du dépôt] : il crée la base, les tables, l'utilisateur ayant les droits d'accès à la base, et il remplit la base avec des données de test.
Le responsable créé pour les tests a pour login `admin_rh`. Son mot de passe est celui défini dans le script avant le hachage SHA2.
Lancer l'application depuis le code
Récupérer le code du commit voulu et l'ouvrir dans Visual Studio.
Vérifier que la chaîne de connexion de la classe Access correspond à votre serveur MySQL et à l'utilisateur créé par le script.
Exécuter l'application.
Installer l'application sur un autre poste
Récupérer le fichier d'installation [À COMPLÉTER : nom du fichier .msi ou setup.exe, dans le dépôt].
Lancer l'installation et suivre les étapes.
S'assurer que MySQL est installé sur le poste et que le script de la base a été exécuté.