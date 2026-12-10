<div align="center">

# 🛠️ ShelfCheck: Technical Documentation

Database, API, project structure and setup for developers.

[← Back to main README](README.md)

</div>

---

## 📑 Contents

- [Project Structure](#-project-structure)
- [Database](#-database)
- [Nearby Search Query](#-nearby-search-query)
- [API](#-api)
- [Getting Started](#-getting-started)

## 📁 Project Structure

```
shelfcheck/
├── mobile/                      # React Native (Expo) app
│   ├── app/                     # Screens (Expo Router)
│   │   ├── (tabs)/
│   │   │   ├── index.tsx        # Home: search and radius
│   │   │   ├── saved.tsx
│   │   │   └── profile.tsx
│   │   ├── results.tsx          # Search results
│   │   ├── store/[id].tsx       # Store detail
│   │   ├── dashboard.tsx        # Owner dashboard
│   │   └── login.tsx
│   ├── components/
│   │   ├── SearchBar.tsx
│   │   ├── RadiusSelector.tsx
│   │   ├── StoreCard.tsx
│   │   └── StockBadge.tsx
│   ├── hooks/
│   │   ├── useLocation.ts
│   │   └── useNearbyStores.ts
│   ├── services/
│   │   └── api.ts               # API client
│   ├── constants/
│   │   └── config.ts            # Default radius, limits
│   ├── app.json
│   └── package.json
│
├── server/                      # Node.js + Express API
│   ├── src/
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── search.routes.js
│   │   │   └── inventory.routes.js
│   │   ├── controllers/
│   │   ├── middleware/
│   │   │   └── auth.js
│   │   ├── db/
│   │   │   ├── pool.js
│   │   │   ├── schema.sql
│   │   │   └── seed.sql
│   │   └── app.js
│   ├── .env.example
│   └── package.json
│
├── docs/
│   └── wireframes/
├── .gitignore
├── LICENSE
├── README.md
└── TECHNICAL.md
```

## 🗃️ Database

PostgreSQL with the PostGIS extension.

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE users (
  id            SERIAL PRIMARY KEY,
  email         TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  role          TEXT NOT NULL CHECK (role IN ('shopper', 'owner'))
);

CREATE TABLE stores (
  id        SERIAL PRIMARY KEY,
  owner_id  INT REFERENCES users(id),
  name      TEXT NOT NULL,
  location  GEOGRAPHY(Point, 4326) NOT NULL,
  opens_at  TIME,
  closes_at TIME
);
CREATE INDEX stores_location_idx ON stores USING GIST (location);

CREATE TABLE items (
  id       SERIAL PRIMARY KEY,
  name     TEXT UNIQUE NOT NULL,
  category TEXT
);

CREATE TABLE inventory (
  store_id   INT REFERENCES stores(id) ON DELETE CASCADE,
  item_id    INT REFERENCES items(id)  ON DELETE CASCADE,
  status     TEXT NOT NULL CHECK (status IN ('available', 'low', 'out')),
  price      NUMERIC(10, 2),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (store_id, item_id)
);
```

## 📍 Nearby Search Query

```sql
SELECT s.id, s.name, i.status, i.price, i.updated_at,
       ST_Distance(s.location, ST_MakePoint($lng, $lat)::geography) AS distance_m
FROM stores s
JOIN inventory inv ON inv.store_id = s.id
JOIN items i       ON i.id = inv.item_id
WHERE i.name ILIKE $item
  AND ST_DWithin(s.location, ST_MakePoint($lng, $lat)::geography, $radius)
ORDER BY distance_m;
```

`$radius` is in metres. It defaults to `500` and the API caps it at `5000`.

## 🔌 API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Sign in and receive a token |
| `GET` | `/search?item=butter&lat=30.41&lng=77.97&radius=500` | Nearby stores with the item |
| `GET` | `/stores/:id` | Store details and stock list |
| `PUT` | `/inventory/:storeId/:itemId` | Owner updates stock status or price |

### Search parameters

| Parameter | Required | Default | Notes |
|---|---|---|---|
| `item` | Yes | none | Item name, case-insensitive |
| `lat` | Yes | none | Shopper latitude |
| `lng` | Yes | none | Shopper longitude |
| `radius` | No | `500` | Metres, between 100 and 5000 |

## 🚀 Getting Started

**Prerequisites:** Node.js, PostgreSQL with PostGIS, and the Expo Go app or an emulator.

```bash
# Database
createdb shelfcheck
psql shelfcheck -f server/src/db/schema.sql
psql shelfcheck -f server/src/db/seed.sql

# Backend
cd server
cp .env.example .env
npm install
npm run dev

# Mobile app
cd mobile
npm install
npx expo start
```