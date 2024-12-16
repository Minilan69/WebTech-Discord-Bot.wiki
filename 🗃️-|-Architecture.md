Bienvenue sur la page dédiée à l’**architecture du projet WebTech Discord Bot** ! 🚀  
Découvrez comment ce bot a été conçu pour offrir des fonctionnalités robustes et une structure claire, facilitant son développement et sa maintenance.  

## **🛠️ Structure générale**  
L’architecture du bot est organisée en plusieurs dossiers et fichiers principaux pour garantir une **modularité maximale** et une **facilité d’évolution**.  

- **🎯 Objectif :** Simplifier l’ajout de nouvelles fonctionnalités et la gestion des commandes.  
- **📌 Point central :** Chaque fonctionnalité est isolée dans un fichier ou dossier spécifique pour une meilleure lisibilité.  


## **📂 `assets` - Ressources visuelles**  
Regroupe toutes les images utilisées par le bot

## **📂 `commands` - Commandes du bot**  
Organise les commandes en deux catégories distinctes pour une meilleure gestion :  
- **`admins/`** : Commandes réservées aux administrateurs  
- **`public/`** : Commandes accessibles à tous les utilisateurs  

## **📂 `events` - Gestion des événements**  
Centralise tous les événements déclenchés automatiquement par le bot 
- **🧩 Modularité :** Chaque événement est séparé dans son propre fichier pour une meilleure lisibilité

## **📄 `index.js` - Point d’entrée du bot**  
Le fichier principal qui initialise le bot, connecte les commandes et active les événements  

## **🔑 Points forts de l’architecture**  
- **Modularité :** Chaque fonction est isolée dans un fichier, facilitant les modifications  
- **Extensibilité :** La structure est prête à accueillir de nouvelles fonctionnalités au fil du temps  