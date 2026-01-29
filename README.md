# Keycloak SSO Docker Environment

A complete Docker-based **Keycloak SSO** environment using PostgreSQL as the database.

This repository is suitable for:
- Single Sign-On (SSO)
- OAuth2 / OpenID Connect authentication
- Local development & testing
- CI pipelines

---

## 🚀 Services

- **Keycloak** (latest)
- **PostgreSQL** (persistent storage)

---

## 📦 Requirements

- Docker
- Docker Compose v2

---

## ⚙️ Environment Setup

Copy environment example:

```bash
cp .env.example .env
```

Edit values as needed.

---

## ▶️ Run Keycloak

```bash
docker compose up -d
```

---

## 🌐 Access Keycloak

- Admin Console: http://localhost:8080
- Username: `admin`
- Password: value from `.env`

---

## 🔐 Realm Import

Place realm JSON files inside:

```
./realm
```

They will be automatically imported on startup.

---

## 🧪 Stop Containers

```bash
docker compose down
```

Remove volumes:

```bash
docker compose down -v
```