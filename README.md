# eMonnaie - API et base de données

Restitution numérique de la petite monnaie (commerçant -> client). Node.js/Express, PostgreSQL 16, JWT.
Contenu : API REST (`src/`), schéma SQL (`db/schema.sql`), tests de validation T01-T12 (`tests/`), déploiement Docker.

## 1. Déploiement (Docker)
```bash
cp .env.example .env          # puis éditer les secrets
docker compose --env-file .env up -d --build
docker compose exec -e ADMIN_TEL=+24100000000 -e ADMIN_PASSWORD='MotDePasseFort1' api npm run seed:admin
curl http://localhost:3000/health      # {"status":"ok"}
```
## 2. Tests de validation
Base PostgreSQL de test (ne jamais pointer vers la base de production : le test réinitialise le schéma) :
```bash
docker run -d --name pgtest -e POSTGRES_PASSWORD=test -e POSTGRES_DB=emonnaie_test -p 5433:5432 postgres:16
npm install
DATABASE_URL=postgres://postgres:test@localhost:5433/emonnaie_test npm test
```
Les tests couvrent : inscription + OTP, doublon, OTP erroné, connexion, verrouillage, validation d'un commerçant,
scan du QR Code, transfert, solde insuffisant, PIN erroné, ROLLBACK, contrôle des rôles.

## 3. Parcours manuel (curl)
1. `POST /auth/register` puis `POST /auth/verify-otp` (en production, l'OTP part par SMS ; hors production il est renvoyé dans `otpDebug`).
2. Commerçant : validation par l'administrateur (`PATCH /admin/merchants/:id {"decision":"VALIDER"}`), puis `POST /auth/login`.
3. `POST /wallet/topup` (crédit simulé), `GET /users/qr/:id` (scan du QR Code), `POST /transactions` `{idBeneficiaire, montant, pin}`.
4. `GET /transactions`, `GET /receipts/:reference`.

## Limites connues
Passerelle SMS et Mobile Money simulés ; application mobile et interface d'administration non incluses ; à placer derrière HTTPS (reverse proxy) en production.
# emonnaie
# emonnaie
