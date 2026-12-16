# Application MediaTek86 – Gestion du personnel

Application de bureau C# (Windows Forms) écrite sous Visual Studio Community 2026 et exploitant une base de données MySQL.

> Les passages marqués **[À COMPLÉTER]** sont à remplacer par tes propres informations avant de publier ce fichier.

**Important :**
Si, lors de l'exécution, vous obtenez une erreur d'accès à la BDD de type :
`Error: 0 : Retrieval of the RSA public key is not enabled for insecure connections.`
alors il faut ajouter le paramètre suivant dans la chaîne de connexion :
`AllowPublicKeyRetrieval=True;`
La chaîne de connexion se trouve dans la classe `Access` (paquetage `dal`).

## Présentation de l'application

### Contexte

InfoTech Services 86 (ITS 86) est une Entreprise de Services Numériques (ESN) qui a remporté le marché de la gestion du parc informatique et de l'informatisation de plusieurs activités du réseau des médiathèques de la Vienne, MediaTek86.
Dans chaque médiathèque, plusieurs services emploient du personnel : le service **administratif**, la **médiation culturelle** et le service **prêt**.

### But de l'application

Le responsable du personnel souhaite disposer d'un petit utilitaire pour **gérer le personnel des médiathèques et suivre ses absences**.
L'application est destinée à un seul type d'utilisateur : le **responsable**, qui doit d'abord s'authentifier. Aucune fonctionnalité n'est accessible sans connexion.

### Structure de la BDD

La base de données est au format MySQL (moteur InnoDB). Elle contient 5 tables :

| Table | Contenu |
| --- | --- |
| `service` | Les services (administratif, médiation culturelle, prêt). Contenu non modifié par l'application. |
| `motif` | Les motifs d'absence (vacances, maladie, motif familial, congé parental). Contenu non modifié par l'application. |
| `personnel` | Le personnel : `idpersonnel`, `nom`, `prenom`, `tel`, `mail`, `idservice`. |
| `absence` | Les absences : `idpersonnel`, `datedebut`, `datefin`, `idmotif`. La clé primaire est (`idpersonnel`, `datedebut`). |
| `responsable` | Une seule ligne : `login` et `pwd`, ce dernier haché avec `SHA2(..., 256)`. |

Les absences d'un personnel sont supprimées avec lui (`ON DELETE CASCADE` sur la clé étrangère `idpersonnel` de la table `absence`).

**[À COMPLÉTER]** Ajouter ici l'image du MCD (export Looping) :
`![MCD](lien_vers_l_image)`

### Interface et fonctionnalités

L'application comporte 3 fenêtres :

- **Authentification** : saisie du login et du mot de passe du responsable.
- **Gestion du personnel** : liste du personnel, ajout, modification, suppression, accès aux absences d'un personnel.
- **Gestion des absences** : liste des absences d'un personnel, ajout, modification, suppression.

**[À COMPLÉTER]** Ajouter les captures d'écran des 3 fenêtres :
`![Authentification](lien)` `![Personnel](lien)` `![Absences](lien)`

L'application permet de :

- **se connecter** (login et mot de passe contrôlés dans la base, le mot de passe étant haché côté MySQL) ;
- **afficher** la liste du personnel (nom, prénom, tel, mail, service) ;
- **ajouter** un personnel ;
- **modifier** un personnel (avec confirmation) ;
- **supprimer** un personnel (avec confirmation, ses absences sont supprimées avec lui) ;
- **afficher les absences** d'un personnel, de la plus récente à la plus ancienne ;
- **ajouter** une absence (date de début, date de fin, motif) ;
- **modifier** une absence (avec confirmation) ;
- **supprimer** une absence (avec confirmation).

Contrôles réalisés :

- tous les champs doivent être remplis ;
- la date de fin d'une absence ne peut pas être antérieure à la date de début ;
- une absence ne peut pas être enregistrée sur un créneau où une absence est déjà programmée pour ce personnel ;
- en cas d'erreur de connexion, une alerte est affichée.

### Diagramme de paquetage

L'application est structurée dans le respect du pattern MVC.

**[À COMPLÉTER]** Ajouter l'image du diagramme de paquetage :
`![Diagramme de paquetage](lien_vers_l_image)`

#### Explications sur les couches supplémentaires

L'application contient 2 paquetages supplémentaires par rapport au MVC classique :

- `bddmanager` : contient la classe `BddManager`, qui permet d'accéder à la base de données MySQL et d'exécuter les requêtes (classe indépendante et réutilisable).
- `dal` (Data Access Layer) : répond aux demandes du paquetage `controller` et exploite `bddmanager` en lui demandant d'exécuter des requêtes.

L'avantage de cette architecture est l'isolement de la connexion (`bddmanager`) par rapport au reste de l'application. Le contrôleur ne sait pas d'où viennent les données. Changer de SGBDR reviendrait à ne modifier que la classe `BddManager`.

#### Présentation du cheminement

L'application démarre sur la vue d'authentification.
Chaque vue crée une instance du contrôleur qui lui est dédié et lui demande les données dont elle a besoin (affichage ou demandes de modification).
Le contrôleur fait appel aux classes de la couche `dal`, qui contiennent les requêtes SQL et sollicitent `BddManager` pour les exécuter.
Les classes du paquetage `model` correspondent aux tables de la base : `Responsable`, `Personnel`, `Service`, `Absence` et `Motif`. Elles ne contiennent que la structure des données (propriétés, constructeurs).

**[À COMPLÉTER]** Vérifier que les noms ci-dessus (classes, contrôleurs) correspondent bien à ton code.

## Étapes de construction

Les différents commits montrent la création de l'application étape par étape.

**[À COMPLÉTER]** Remplacer les intitulés ci-dessous par les messages exacts de tes commits.

### Commit « Phase 1 : structure MVC et vues »

Création des paquetages `view`, `controller`, `model`, `dal` et `bddmanager`, et des trois fenêtres (visuel uniquement, sans fonctionnalité).

### Commit « Phase 2 : modèle, connexion et documentation technique »

Ajout de la classe `BddManager` (singleton de connexion à MySQL), de la classe `Access` (chaîne de connexion) et des classes métiers du paquetage `model`.
Génération de la documentation technique au format chm à partir des commentaires normalisés.

### Commit « Phase 3 : fonctionnalités »

Codage des 8 cas d'utilisation : connexion, gestion du personnel et gestion des absences. Chaque fonctionnalité a été testée avant d'être sauvegardée.

### Commit « Phase 4 : documentation technique mise à jour »

Mise à jour de la documentation technique et correction des commentaires.

### Commit « Phase 5 : installeur et script SQL »

Création de l'installeur de l'application et du script complet de la base de données.

## Documentation

- **Documentation technique** : fichier chm intégré au dépôt **[À COMPLÉTER : chemin du fichier]**.
- **Documentation utilisateur** : vidéo de démonstration de 5 minutes **[À COMPLÉTER : lien]**.

## Installation

Il est possible de tester l'application étape par étape (commit par commit) ou directement dans sa version finale.

### Prérequis

- Un SGBDR MySQL (par exemple en installant WampServer ou un logiciel équivalent).
- De préférence un IDE pour manipuler le code (cette application a été réalisée sous Visual Studio Community 2026).
- Le paquet NuGet `MySql.Data` (restauré automatiquement à l'ouverture du projet).

### Mise en place de la base de données

1. Ouvrir phpMyAdmin (ou un client MySQL).
2. Exécuter le script **[À COMPLÉTER : nom du fichier .sql, à la racine du dépôt]** : il crée la base, les tables, l'utilisateur ayant les droits d'accès à la base, et il remplit la base avec des données de test.
3. Le responsable créé pour les tests a pour login **[À COMPLÉTER]**. Son mot de passe est celui défini dans le script avant le hachage `SHA2`.

### Lancer l'application depuis le code

1. Récupérer le code du commit voulu et l'ouvrir dans Visual Studio.
2. Vérifier que la chaîne de connexion de la classe `Access` correspond à votre serveur MySQL et à l'utilisateur créé par le script.
3. Exécuter l'application.

### Installer l'application sur un autre poste

1. Récupérer le fichier d'installation **[À COMPLÉTER : nom du fichier .msi ou setup.exe, dans le dépôt]**.
2. Lancer l'installation et suivre les étapes.
3. S'assurer que MySQL est installé sur le poste et que le script de la base a été exécuté.
