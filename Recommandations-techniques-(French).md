# Recommandations techniques - Challenge UN

## Contexte :

AgoraSoft est un CMS multi-base de données, multilingue développé en PHP basé sur les framework Templeet, Sencha ExtJs, Twitter Bootstrap.
Il peut être utilisé de façon autonome ou mis en œuvre dans le cadre d'un réseau comme celui de Construction21, réseau international sur la construction durable, construit autour d'une plateforme centrale et internationale en Anglais  (structure en étoile).
Le réseau est uniforme dans sa structure, c'est à dire que les fonctionnalités (modules, listés ci-après) sont déployées sur l'ensemble du réseau. La cohérence permet ainsi de réaliser des partages de données entres les plateformes. Chaque contenu peut être traduit de sa langue d'origine vers l'anglais pour être visible sur la plateforme centrale. Les contenus traduits d'une plateforme sont également visibles sur chacune des autres plateformes locales.
Un compte membre permet d’accéder à l'ensemble du réseau ou partiellement.  Un membre peut s'enregistrer à partir d'une plateforme locale ou depuis la plateforme centrale. L'identification peut se réaliser n'importe où sur le réseau cependant les données membres sont sur la plateforme centrale.

Points forts :
* Personnalisation par pays dans la langue nationale
* Capacité de déploiement (duplication sur des territoires) avec la prise en compte des spécificités locales (en conservant une structure similaire)
* Rapidité de l'extraction des données à travers le réseau

 Points faibles : 
* Peu de management centralisé
* Pas d'extraction globalisée des langues natives
* Duplication des données utilisateurs
* Mise à jour des modèles de données lourde
* Gestion de l'ACL limitée

 Exemples de modules :
* Outils de notifications automatiques
* Gestionnaire de news, événements, Unes
* Gestionnaire de formations, organismes de formation
* Gestionnaire de pages statiques
* Gestionnaire utilisateurs, organisations, réseaux
* Gestionnaire de pages d'accueil
* Module concours (dédiés aux études de cas)
* FAQ
* Gestion publicitaire
* Gestion de flux entrant de données (partenariats médias )
* Form Builder (utilisé pour les études de cas)
* Gestion des commentaires
* Outils de reporting des activités (utilisateur & administrateur)
* Gestion documentaire
* Module social basé sur Elgg

## Solution logicielle de nouvelle génération
Objectif : Réaliser une solution logicielle type CMS dans le cadre d'un réseau de plateformes multilingues pouvant être définies suivant des critères de langue(s), pays, grandes régions, ou thématiques. La topologie du réseau de plateformes doit permettre une administration centralisée de l'information et un accès performant à l'information sachant que les données pourront être hébergées sur des lieux différents que ce soit en Europe, Amérique du Sud, Asie, etc.

Il s'agira de travailler sur trois aspects distincts de la solution logicielle. Le premier aspect consistera à définir un processus de génération de schémas de données reposant sur des form builder, qui permettront de créer tous types de contenu (portail, news, études de cas, organisations etc.). L'intérêt est double : faciliter le déploiement de nouvelles solutions et faciliter les futures mutations des modèles existants. Le deuxième aspect concerne la définition d'une architecture réseau et la conception des processus d'extraction d'informations et de publication d'informations, sachant qu'il faudra assurer une qualité d'accès à l'information qui peut être répartie sur l'ensemble du réseau, et globaliser la gestion de l'information (consultation en Front et l'administration en Back). Le troisième aspect concerne la gestion des interfaces utilisateurs pour permettre à chacun d'avoir une interface personnalisée en fonction de ses préférences et de son profil.

Exemples d'extraction possibles : 
* Tous les contenus par type, en langue française pour une mise en visibilité sur un portail Francophonie.
* Tous les contenus concernant le low carbon, peu importe la langue. 

La solution logicielle développée sera testée dans le cadre du projet Construction21 en intégrant la configuration des études de cas de différents pays dans différentes langues afin de générer une base de données multilingue de cas.

## Architecture
Il s'agit de définir une topologie du réseau de plateformes et de développer les fonctionnalités d'accès, de modification, de publication en fonction des contraintes associées. Actuellement deux architectures ont retenues notre attention : 
le réseau en étoile où on aurait un serveur maître et des serveurs clients ou le réseau maillé où toutes les informations sont distribuées.Une version hybride de l’architecture pourrait être envisagée sachant que les deux architectures précédentes présentent leurs lots d’avantages et d’inconvénients et il s’agira de motiver votre choix.

1/ Les donnéesLes données que nous traitons sont par essence localisées sur un territoire et caractérisées par un ensemble d’attributs reflétant ce territoire, par exemple une étude de cas bâtiment (C21) est, entre autre, caractérisée par des réglementations issues de la région. L’architecture proposée devra tenir compte de la dimension spatiale de la donnée et du réseau. Cette spatialité se traduit également par une/des langues spécifiques pour l’exprimer et il faut garder cet aspect multi-lingue.
Les données seront hébergées sur différents serveurs afin d'optimiser les accès pour les pays (ex la Chine) L'utilisation de CDN pourra être une solution quant à l'optimisation de chargement des assets.

2/ Caractéristiques d'un portailUn portail pourra être défini de plusieurs manières et fera l'objet d'une interface de configuration à partir du backoffice manager.Les critères retenus sont :
* Une ou plusieurs langues
* Un ou plusieurs pays
* Un mot clé ou plusieurs
* Un ensemble d'utilisateursLa création d'un portail utilisera un ou plusieurs types de critères cités précédemment pour initialiser le moteur d'extraction et reposera lui aussi sur un form builder pour sa catégorisation.

La création d'un portail implique la reconnaissance de celui-ci par les autres afin d'étendre la zone de données et la reconnaissance de la langue.

## Modèle de données
Le modèle de données actuel ne permet pas aisément d'effectuer des modifications de l'architecture des données. Un nouveau modèle de données permettrait d'adapter sans développement technique les architectures pour s'adapter plus facilement aux nouvelles réglementations dans le cas des études de cas bâtiments par exemple. Pour cela l'idée serait de pouvoir créer via une interface des types de données (ex: type étude de cas bâtiment) qui serait défini de manière non limitée par un certain nombre de champs le catégorisant (reposant sur un form builder). Ainsi il serait possible à tout moment de faire évoluer. La modification du modèle de données aura pour conséquence la modification sur l'ensemble du réseau des modèles similaires, dans notre exemple, les études de cas.

Développé sous forme MVC, le contrôleur ainsi que la vue seront modifiés automatiquement. La vue dépendra d'un template qui lui pourra être défini séparément.
Le form builder devra proposer l'ensemble des types utilisés généralement (text field, date field, multi field, web editor, auto completion, combo box etc. 

Exemples de librairies disponibles en Open Source :  
Pour react : https://github.com/mozilla-services/react-jsonschema-form  
Pour angular: https://github.com/json-schema-form/angular-schema-form  

Qualification de la donnée :
* Langue (non obligatoire pour les contenus non traduits)
* Si nécessite une traduction- Un owner (utilisateur, un groupe d'utilisateurs, personne, tout le monde)
* Accès : (public, groupe d'utilisateurs, manager, personne, tout le monde)
* Période d'activation
* Autres ?

Multilinguisme :
Une gestion via fichier YAML permettra de paramétrer les dictionnairesUn découpage par type pourra être proposé afin de simplifier la gestion en ligne.
Dans le cadre de l'application sur le projet Construction21, une architecture de données pour les études de cas bâtiments sera fournie via un tableur afin de paramétrer le modèle.

## Management
Une interface backoffice permettra de créer les modèles de données, la création de portails, la gestion des utilisateurs, la gestion d'ACL (par langue, pays, mot clés), la gestion des données (études de cas), via une interface de publication, modération et traduction (langues identifiées sur le réseau)

## Mise en œuvre
Fonctionnalités déployées :
* Création de plusieurs portails via le back office.
* Back office de gestion (portails, membres, types de données (étude de cas dans cet exemple mais pourra intégrer news, organisation lorsque de nouveaux types seront créés)
* Une interface de traduction automatique affecté aux types de données (étude de cas dans cet exemple, avec possibilité de modifier la traduction)- Une interface d'inscription
* Une interface de gestion de préférences utilisateurs (définies via le form builder)
* Une interface de publication d'étude de cas front office pour les utilisateurs.
* Page d'accueil des portails et page personnalisée du membre (extraction des études de cas en fonction de critères)

Import des données (études de cas) actuelles sur les portails initialisés qui seront fournies via un tableur pour les 4 portails cités ci-dessous)

Livrables attendus :
Une version finalisée d'un réseau de plateformes intégrant :
* 1 portail International en Anglais, 1 portail français, 1 portail marocain, 1 portail espagnol.   (La définition de portail étant dynamique, nous nous limiterons à 4 portails pour la démonstration)
* Proposition d'une UI avec une UX optimale
* Justification des modèles définis
* Justification de l'architecture
* Code commenté

## Spécifications techniques (recommandations)
Technologies souhaitées (dans leur dernière version) : 
* Back: Framework PHP Laravel ou Symphony
* Front: Angular ou ReactJs
* Données: MariaDb ou autre
* CSS: Bootstrap, UIkit ou autre (Responsive)

