# Documentation UML - Showcase

## Description

Le projet Showcase est un portail de gestion des projets étudiants et des portfolios.

Les étudiants peuvent publier leurs projets avec des fichiers et des liens GitHub.

Les professeurs peuvent évaluer les projets.

Les employeurs peuvent consulter les portfolios et les projets publiés.

---

## Classes principales

### Utilisateur

Attributs :
- id
- nom
- prenom
- email
- motDePasse

### Etudiant

Attributs :
- programme
- bio

### Professeur

Attributs :
- departement

### Employeur

Attributs :
- entreprise
- poste

### Projet

Attributs :
- titre
- description
- dateSoumission
- statut
- githubUrl

### Portfolio

Attributs :
- description
- photoProfil
- dateCreation

---

## Relations UML

Etudiant possède un Portfolio.

Etudiant soumet des Projets.

Portfolio contient des Projets.

Projet contient des Fichiers.

Projet reçoit une Evaluation.

Professeur évalue des Projets.

Employeur consulte des Portfolios.

Employeur consulte des Projets.

Utilisateur reçoit des Notifications.

Etudiant possède des Compétences.



