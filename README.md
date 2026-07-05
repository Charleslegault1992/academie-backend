# Academie en ligne

API backend pour une plateforme de cours en ligne style mini-Moodle.

## Technologies

- Node.js
- Express
- TypeScript
- Prisma
- Neon PostgreSQL
- JWT
- Axios
- Bcrypt

## Installation

```bash
npm install
```

## Variables d'environnement

Creer un fichier `.env` a la racine du projet.

```env
DATABASE_URL="lien_neon"
JWT_SECRET="secret_jwt"
PORT=3000
TRIVIA_API="https://opentdb.com/api.php"
```

## Base de donnees

```bash
npx prisma migrate dev
npx prisma generate
```

## Demarrer le serveur

```bash
npm run dev
```

Le serveur demarre sur :

```text
http://localhost:3000
```

## Authentification

```text
POST /auth/register
POST /auth/login
```

## Cours

```text
GET /cours
GET /cours/:id
POST /cours
PUT /cours/:id
DELETE /cours/:id
```

## Lecons

```text
GET /cours/:id/lecons
POST /cours/:id/lecons
PUT /cours/:id/lecons/:leconId
DELETE /cours/:id/lecons/:leconId
```

## Inscriptions

```text
GET /inscriptions
POST /inscriptions
PUT /inscriptions/:id/progression
```

## Quiz

```text
POST /quiz/generer
GET /quiz
PUT /quiz/:id/score
```

## Utilisateurs

```text
GET /utilisateurs
GET /utilisateurs/:id
PUT /utilisateurs/:id/role
DELETE /utilisateurs/:id
```

## Roles

```text
ETUDIANT
FORMATEUR
ADMIN
```

## Securite

Les mots de passe sont hashes avec bcrypt.

Le login retourne un token JWT.

Les routes protegees demandent un header :

```text
Authorization: Bearer TOKEN
```

```text
401 = token manquant ou invalide
403 = utilisateur connecte mais role refuse
```

## Tests

Les tests sont dans le fichier :

```text
test.rest
```

\*\*\*\* README.md genere par AI
