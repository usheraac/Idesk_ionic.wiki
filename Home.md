# Welcome to the Idesk_ionic wiki!
* _version d’Ionic :  ionic 3_
* _Back end : Firebase de google_
 
 ##    I. Description du projet
## But : réaliser une application qui permet de gérer les incidents dans une entreprise.

1-gestionnaire des employés (création, suppression, modification). L’employé est défini par son nom, prénom, département, téléphone, adresse email, fonction.  
Un employé peut créer un ou plusieurs incidents

2-gerer les incidents (création, suppression, modification). L’incident est caractérisé par son numéro, sa date de création, titre, catégories, statut, le deadline, le niveau de priorité, l’employé en charge.
Un incident est assigné à un seul employé 

3-un administrateur qui peut être un employé, doit pouvoir distribuer/
Assigner et faire le suivi des incidents, créer de nouveaux employés. Il devrait avoir une partie spéciale avec plus de privilège qu’un employé standard. 

## II. Explication du fonctionnement avec copies d’écran ( seul le mode administrateur est actif)
   
##  1. Se connecter grâce à un formulaire de connexion 
	Paramètre de connexion :
		**Email : root@ecam.be**
		**Password : root2019**

Cette partie permet à  l’admin de créer de nouveau User pour l’application, il peut se connecter et se deconnecter . Pour cela , j’utilise le service d’authentification intégré dans firebase.  
    a) Installer Firebase dans notre projet avec NPM :	-npm install firebase – save
    b) Creation d’un compte Firebase
    c) Ajout d’un nouveau projet « Idesk-ionic »
    d) Ajout de Firebase à notre projet en copiant-collant la configurationi dans le constructeur de AppComponent.ts
    e) Creation des fichiers auth.service.ts, auth.ts et  auth.html pour la gestion de l’authentification

##     2. Page permettant la gestion des employés
Cette page permet de créer, ou supprimer un nouvel User. Quand des opérations sont fait, les données peuvent être Enregistrer sur la base de données  NoSql de firebase grâce à l’API, sinon nous pouvons récupérer les données déjà sauvegarder lors  des opérations précedentes.

##     3. Page permettant la gestion des incidents
Identique à la page de gestion employés

##     4. page de fonctions
Pour l’instant nous avons les fonctions ajouter un employé et ajuter un incident.

##   5. Création d’un nouvel employé
Pour la creation d’un nouvel employé, il faut appuyer sur le crayon et le formulaire de création ci-contre s’affichera.
Nous avons un formulaire identique pour la création d’un nouveau  incident.

##     6. Suppresion d’un employé ou d’un incidents
Lorsqu’on appui sur le boutton supprimer, un alert s’affiche pour demander à l’utilisateur s’il est sûr de vouloir effectuer cette opération. Il a alors le choix entre annuler la suppression ou la confirmer.

##     7. Modifier des informations d’un employé ou un incident
Pour le moment, la fonction de modification n’est pas entièrement implémentée. 
Nous pouvons juste afficher de manière spécifique les informations d’un employé ou d’un incident. Et annuler grâce un « pop() » l’opération de modification.

##     8. Enregistrement/récuperation des données grâce à l’api Firebase
Après modification des données, nous pouvons enregistrer nos données de manière asynchrone en  ligne sur la base de données Firebase associée à notre projet. 
Qu’on soit entrain de faire un enregistrement ou une récupération, un message toast apparaît pour informer le User du bon deroulé de l’opération ou d’une erreur eventuelle. 
Le message est implémenter dans les fonctions « onSaveList() » et « onfetchList() » , et à comme paramètre « message », une « duration » de 3000 et la « position » en bottom.


##     9. Les informations Firebase du projet
    • nous avons juste 2 Users actuellement capable de s’authentifier 
    • notre base de données firebase contient 2 collections représentant les employés et les incidents

    ## 10. Structure du repertoire
    • IDE utilisé : Webstorm
    • sous-dossier « page » :nos pages qui subissent des « push » ou « pop » 
    • sous-dossier « services » : contient nos différents services
    • sous-dossier « models » : contient nos modéles de données
    • sous-dossier « app » : contient les fichiers de configuration de notre application

##     III. Conclusion : objectifs atteints / non atteints, les pistes d'ameliorations 
###     a) Les objectifs atteints

 1. Intégration d’une méthode d’authentification
 2. Intégration d’un backend firebase et l’API y associé
 3. Synchronisation avec la base de données NoSql de FireBase
 4. Implémantion des formulaires par la méthode réactive  pour récevoir les Informations du User
 5. Implemantion d’un menu latéral
 6. Intégration de services pour partager des informations entre composant
 7. Création et manipulation des pages avec les méthodes pop() et push()
 8. transmission des données entre les pages grâce au NavParams
 9. Navigation avec des Tabs
 10. Utilisation des lists
 11. Utilisation des cards
 12. Implémentation des Alerts en cas suppression
 13. Utilisation des modals pour  ajouter des pages spécifiques au stack
 14. Utilisation de Grid pour structurer l’affichage 

   ###  b) Les objectifs non atteints 
    • la page de modification n’est pas entierement faite (Raison : la liaison avec model grâce au Ng-model crée un bug et bloque toute l’application. J’ai pas pu trouver les raisons de ce bugs et je n’avais plus assez de temps pour faire de recherche)

 ###    c) Les pistes d’amélioration 
    • migration d’ionic 3 vers ionic 4
    • Intégré une liste de choix automatique des employés lors de la création d’un incident ( solution : liaison avec le model pour récuperer les employés exitants) 
    • Appliquer les technologies et techniques de tests et intégrations continues (jenskin) pour une meilleur qualité 
    • Revoir l’aspect sécurité et l’attribution des rôles 




## Sources :
* Site web  ionic : https://ionicframework.com/
* Site web Angular : https://angular.io/
* tutoriel sur ionic 3 : https://openclassrooms.com/fr/courses/5098931-developpez-une-application-mobile-multiplateforme-avec-ionic-3/5139536-integrez-un-backend-creation-et-authentification
* tutoriel sur Angular : https://openclassrooms.com/fr/courses/4668271-developpez-des-applications-web-avec-angular
* site  web : https://www.wikipedia.org/
* tutoriel  ionic :https://www.youtube.com/watch?v=r2ga-iXS5i4&t=6278s

