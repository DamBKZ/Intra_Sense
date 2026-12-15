# Intra_Sense

Intranet de prise de décisions collaboratives, conçu autour des besoins de l'association MakeSense, dont les membres sont répartis dans le monde entier. Projet de formation.

Réalisé en équipe de 4 à la Wild Code School, en 8 sprints d'une semaine.

## Fonctionnalités

- **Décisions** : création, catégories, consultation des décisions en cours ou archivées
- **Participation** : vote pour ou contre, modifiable, et commentaires
- **Rôles par décision** : animateurs, experts et personnes impactées
- **Comptes** : inscription, connexion et profil
- **Administration** : validation ou refus des inscriptions, gestion des utilisateurs

## Stack

- **Front** : React 18, TypeScript, Vite, CSS Modules
- **Back** : Node.js, Express, MySQL, Joi
- **Authentification** : JWT en cookie HttpOnly, mots de passe hachés avec Argon2

## Lancer le projet

Prérequis : Node.js et MySQL.

```bash
git clone https://github.com/DamBKZ/Intra_Sense.git
cd Intra_Sense
npm install
```

Copiez `server/.env.sample` vers `server/.env` et `client/.env.sample` vers `client/.env`, puis renseignez l'accès à votre base.

```bash
npm run db:migrate
npm run dev
```

L'application est disponible sur http://localhost:3000.

Attention : `db:migrate` supprime puis recrée la base indiquée dans `DB_NAME`. Un nouveau compte doit être validé par un administrateur ; pour créer le premier, passez son `role_id` à 3 dans la table `user`.

## Méthode

Scrum, avec un Scrum Master et un Product Owner différents chaque semaine, une branche par fonctionnalité et des revues de code.

## Mon rôle

Toute l'équipe a travaillé sur l'ensemble du projet, du front au back. J'ai notamment contribué à l'authentification, aux profils utilisateurs, aux cartes de décision et aux votes.
