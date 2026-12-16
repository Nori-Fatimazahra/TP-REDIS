# Express Products API

API Express qui importe les produits de [dummyjson.com](https://dummyjson.com/products) dans **MongoDB** et les expose avec un cache **Redis**.

## Prérequis

- Node.js 18 ou plus
- MongoDB et Redis (en local ou via Docker)

## Installation

```bash
npm install
cp .env.example .env      # optionnel, des valeurs par défaut existent
docker compose up -d      # démarre MongoDB et Redis
npm start
```

Packages utilisés : `express`, `mongodb`, `redis`
(`npm install express redis mongodb`).

## Variables d'environnement

| Variable    | Défaut                      | Description               |
|-------------|-----------------------------|---------------------------|
| PORT        | 3000                        | Port de l'API             |
| MONGO_URL   | mongodb://localhost:27017   | URL MongoDB               |
| MONGO_DB    | shop                        | Nom de la base            |
| REDIS_URL   | redis://localhost:6379      | URL Redis                 |
| CACHE_TTL   | 60                          | Durée du cache (secondes) |

Pour utiliser un fichier `.env`, lancer : `node --env-file=.env src/index.js`.

## Endpoints

### `GET /seed/products`
Récupère tous les produits de dummyjson.com et les ajoute à MongoDB **s'ils n'existent pas déjà** (upsert sur le champ `id`). Le cache `/products*` est invalidé ensuite.

```json
{ "message": "Seed terminé", "fetched": 194, "inserted": 194, "alreadyExisting": 0 }
```

### `GET /products?limit=10&skip=0`
Retourne les produits de la base MongoDB avec pagination.

| Paramètre | Défaut | Description                   |
|-----------|--------|-------------------------------|
| limit     | 10     | Nombre de produits (max 100)  |
| skip      | 0      | Nombre de produits à ignorer  |

Exemple de réponse :

```json
{
  "products": [ ... ],
  "total": 194,
  "skip": 0,
  "limit": 10,
  "cache": "MISS",
  "duration": "12.43 ms"
}
```

- `cache` : `"MISS"` si la réponse vient de MongoDB, `"HIT"` si elle vient de Redis.
- `duration` : durée de traitement de la requête.

## Fonctionnement du cache

Un middleware Redis est appliqué sur toutes les URL commençant par `/products`. La clé de cache est l'URL complète (`cache:/products?limit=10&skip=0`), avec une expiration définie par `CACHE_TTL`.

## Test rapide

```bash
curl http://localhost:3000/seed/products
curl "http://localhost:3000/products?limit=5&skip=0"   # cache: MISS
curl "http://localhost:3000/products?limit=5&skip=0"   # cache: HIT
```
