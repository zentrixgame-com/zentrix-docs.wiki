# Zentrix Platform — Wiki

Bienvenue sur la documentation technique de **Zentrix Platform** (frontend + backend + services + contrats).

> Note : les liens ci-dessous pointent vers des **pages du Wiki**. Si tu n’as pas encore créé ces pages, copie simplement les fichiers `.md` du repo (racine) dans le Wiki en gardant le même nom.

## TL;DR (où commencer)

- **Développeur jeu WebGL (dans le navigateur)** → voir **Web integration** : [auth-for-game-dev](auth-for-game-dev)
- **Développeur jeu PC via Launcher (token Bearer)** → voir **Launcher integration** : [auth-launcher-and-game-dev](auth-launcher-and-game-dev)
- **Auth côté plateforme (cookie httpOnly + CSRF)** → voir : [auth-zentrix-platform](auth-zentrix-platform)

## Architecture (vue d’ensemble)

- **front/** : React + Vite (plateforme web)
- **server/** : Node.js + Express (API)
- **MongoDB** : données applicatives
- **MinIO** : stockage objets (uploads / builds)
- **Seq** : centralisation logs
- **contracts/** : Hardhat + contrats (Vault / MockERC20)
- **deposit-sync/**, **balance-sync/**, **price-sync/** : workers de synchronisation (on-chain / DB)

## Démarrage local (dev)

### 1) Dépendances infra (Mongo / MinIO / Seq / Mailhog)

Lance les services nécessaires en Docker :

```bash
docker compose -f docker-compose.local.yml up -d
```

Arrêt (et suppression volumes) :

```bash
docker compose -f docker-compose.local.yml down -v
```

### 2) Backend API

```bash
cd server
npm install
npm run dev
```

- API : `http://localhost:3001`
- Swagger UI : `http://localhost:3001/api/docs`

### 3) Frontend

```bash
cd front
npm install
npm run dev
```

## Intégration Auth & Jeux

### Auth plateforme (web)

- Wallet = identité
- Signature d’un message (nonce) côté client, vérif côté serveur
- Session via cookie **httpOnly** `zentrix_session` (JWT 15 min)
- CSRF via cookie `zentrix_csrf` + header `x-csrf-token`

Détails : [auth-zentrix-platform](auth-zentrix-platform)

### Web integration (WebGL dans la plateforme)

Ton jeu tourne **sur le même domaine** que la plateforme, donc les cookies de session sont envoyés automatiquement.

Guide : [auth-for-game-dev](auth-for-game-dev)

### Launcher integration (jeu lancé par un launcher)

Le launcher crée une session, ouvre une page navigateur pour que l’utilisateur signe, puis récupère un **JWT** à utiliser en `Authorization: Bearer <token>`.

Guide : [auth-launcher-and-game-dev](auth-launcher-and-game-dev)

### Jeu lancé par le launcher (côté jeu)

Lecture des arguments (token / wallet / gameId) et appels API.

Guide : [auth-game-from-launcher](auth-game-from-launcher)

## Déploiement (prod)

- Les stacks prod sont décrites dans :
  - `docker-compose.prod.yml`
  - `conf/Caddyfile` (reverse-proxy + TLS)

Notes : l’API (`3001`) et le front (`5222`) sont exposés en **127.0.0.1** uniquement, et Caddy proxyfie depuis l’hôte.

## Smart contracts

- Setup Hardhat, node local, déploiement, tests : voir `contracts/README.md`.

## Services de sync (workers)

- **deposit-sync/** : indexe / synchronise les dépôts (on-chain → DB)
- **balance-sync/** : met à jour les balances utilisateurs
- **price-sync/** : met à jour les prix token (ex: Dexscreener)

Chaque service se lance avec :

```bash
npm run start
```

## Références repo

- Backend : `server/` (routes, services, models)
- Frontend : `front/` (pages, components, API clients)
- Contrats : `contracts/`
- Workers : `deposit-sync/`, `balance-sync/`, `price-sync/`
