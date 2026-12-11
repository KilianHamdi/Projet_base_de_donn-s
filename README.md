# Projet_base_de_donnés
 Plateforme de Compétition CTF (Capture The Flag)
Ce projet consiste en la conception et la modélisation d'une base de données pour une plateforme d'organisation de compétitions de cybersécurité de type Capture The Flag (CTF).
Ce dépôt contient les livrables de la Partie 1 du projet, la modélisation conceptuelle selon la méthode Merise.
 Présentation du projet
L'objectif de cette plateforme est de permettre à des organisateurs de créer et d'administrer des événements CTF composés de plusieurs épreuves techniques, et à des joueurs regroupés en équipes de relever ces défis en soumettant des flags.
 Architecture des données (MCD)
La base de données repose sur le formalisme Entité-Association et s'articule autour des entités suivantes :
1. Gestion des utilisateurs
•	PARTICIPANT : Entité mère regroupant les informations communes (id_participant, pseudo, email, hash_mot_de_passe, date_inscription, pays).
•	Spécialisation (ISA - Totale et exclusive) : Un participant est obligatoirement soit un JOUEUR, soit un ORGANISATEUR (sans cumul possible).
2. Gestion des équipes et inscriptions
•	EQUIPE : Regroupe les joueurs sous un nom unique (id_equipe, nom_equipe).
•	INSCRIPTION : Matérialise l'engagement d'une équipe à un événement spécifique à une date donnée (id_inscription, date_inscription).
3. Gestion des compétitions et épreuves
•	EVENEMENT : Définit le cadre temporel et descriptif d'un CTF (id_evenement, nom, description, date_debut, date_fin).
•	DOMAINE : Catégorise les challenges (id_domaine, nom_domaine).
•	EPREUVE : Représente un défi à résoudre (id_epreuve, titre, enonce, difficulte, points, hash_flag).
•	INDICE : Permet d'aider les équipes moyennant un coût en points (id_indice, texte, cout_points).
4. Suivi et résolution
•	SOUMISSION : Enregistre chaque tentative de validation d'un flag par un joueur (id_soumission, date_heure, flag_propose, resultat).
 Règles de gestion principales
•	Équipes : Un joueur peut créer une équipe et doit appartenir à une seule équipe. Une équipe peut s'inscrire à plusieurs événements.
•	Administration : Un organisateur peut créer plusieurs événements et plusieurs épreuves. Il dispose également du droit de disqualifier une équipe d'un événement (avec conservation du motif et de la date_disqualification).
•	Épreuves et Indices : Chaque épreuve appartient à un seul événement et relève d'un unique domaine. Une épreuve peut proposer plusieurs indices que les équipes peuvent débloquer individuellement.
•	Validation : Les joueurs soumettent des flags pour tenter de résoudre les épreuves. La première validation réussie par une équipe est horodatée (date_premiere_validation) pour le calcul du classement.


<img width="965" height="680" alt="image" src="https://github.com/user-attachments/assets/5438fb24-5ff0-4ce7-8efb-9efa557301eb" />




