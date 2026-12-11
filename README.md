Entité / Rôle
PARTICIPANT : Regroupe les informations communes aux utilisateurs.
JOUEUR : Représente les participants qui jouent aux CTF.
ORGANISATEUR : Représente les participants qui organisent les événements.
EQUIPE : Stocke les informations des équipes.
EVENEMENT : Représente les compétitions organisées.
EPREUVE : Contient les défis proposés pendant un événement.
DOMAINE : Identifie les domaines de cybersécurité.
INDICE : Contient les indices associés aux épreuves.
SOUMISSION : Enregistre les tentatives de validation des joueurs.
INSCRIPTION : Représente l'inscription d'une équipe à un événement.
DISQUALIFICATION : Conserve les informations relatives à une disqualification.
3.3 Justification des choix de modélisation
Spécialisation de PARTICIPANT en JOUEUR et ORGANISATEUR
Nous avons choisi une spécialisation de l'entité PARTICIPANT plutôt que de créer deux entités indépendantes.
Cette solution permet de regrouper les informations communes aux utilisateurs et d'éviter de répéter les attributs comme le pseudo, l'adresse email ou le mot de passe.
La spécialisation est totale et exclusive : chaque participant possède obligatoirement un seul des deux rôles.
Séparation de l'entité DOMAINE
Nous avons choisi de créer une entité DOMAINE plutôt que de stocker directement le nom du domaine dans EPREUVE.
Cela permet d'éviter de répéter les mêmes noms de domaines dans plusieurs épreuves et de garantir une meilleure cohérence des données.
.


<img width="965" height="680" alt="image" src="https://github.com/user-attachments/assets/5438fb24-5ff0-4ce7-8efb-9efa557301eb" />




