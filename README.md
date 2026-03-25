# Outil Ticketing

Un système de gestion des tickets de support. Les clients s'inscrivent en tant qu'utilisateurs et peuvent créer des tickets, puis les administrateurs les assignent aux agents, et toutes les parties peuvent consulter le statut des tickets.

## Installation

- Clonez le dépôt avec __git clone__
- Copiez le fichier __.env.example__ vers __.env__ et modifiez-y les identifiants de base de données
- Exécutez __composer install__
- Exécutez __php artisan key:generate__
- Exécutez __php artisan migrate --seed__ (des données de test sont incluses pour vos essais)
- Exécutez __npm install__
- Exécutez __npm run dev__
- Lancez l'URL principale.
- Vous pouvez vous inscrire en tant qu'utilisateur standard ou vous connecter en tant qu'administrateur pour gérer les données avec les identifiants par défaut __admin@admin.com__ - __password__

<h2 align="center">Screenshots</h2>

<p align="center">
<img src="https://i.imgur.com/n2OR75f.png" height="80%" width="80%" alt="Image"/>
<br /><br />
<img src="https://i.imgur.com/umakMZ0.png" height="80%" width="80%" alt="Image"/>
<br /><br />
<img src="https://i.imgur.com/k6q0WaO.png" height="80%" width="80%" alt="Image"/>
<br /><br />
<img src="https://i.imgur.com/Qmh4bed.png" height="80%" width="80%" alt="Image"/>
