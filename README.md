<div align="center">

# 🛒 ShelfCheck

**Check the shelf before you make the trip.**

Real-world stock availability for the stores around you.

[Overview](#-overview) · [Features](#-features) · [Architecture](#-architecture) · [Roadmap](#-roadmap) · [Contributing](#-contributing)

</div>

---

## 📖 Overview

ShelfCheck is a planned platform that lets people check whether an item is available at a nearby store before travelling there. It will launch with a single hostel community and expand to campuses, neighbourhoods and cities.

### The Problem

A shopper travels to a distant store for an everyday item, such as butter, only to find it is out of stock. The time and effort are wasted, and the store loses a sale it never knew about.

### The Solution

A shopper searches for an item and sees which nearby stores have it, how far away they are, the price, and when the information was last updated.

| For shoppers | For store owners |
|---|---|
| Fewer wasted trips | More visibility to nearby customers |
| Compare distance and price | One-tap stock updates |
| Know how recent the information is | Insight into what people search for |

## ✨ Features

### Minimum Viable Product

- **Item search** across nearby stores
- **Stock status:** Available, Low or Out of stock
- **Distance sorting** to find the closest option
- **Store dashboard** for quick inventory updates
- **Freshness indicator** showing the last update time

### Planned Enhancements

- Back-in-stock notifications
- Community-submitted stock reports
- Time-limited item reservation
- Map view

## 🏗️ Architecture

### Data Flow

```mermaid
flowchart LR
    A[Store owner update] --> D[(Database)]
    B[Shopper report] --> C[Validation]
    C --> D
    D --> E[API]
    E --> F[Shopper search]
    F --> G{In stock?}
    G -->|Yes| H[Visit store]
    G -->|No| I[Set alert or try another store]
```

### Proposed Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Shopper app | React Native (Expo) | Single codebase for Android and iOS |
| Store dashboard | React | Browser-based, no installation |
| Backend | Supabase | Database, authentication and live updates |
| Geolocation | PostGIS | Nearest-store queries |
| Hosting | Vercel | Simple dashboard deployment |

### Data Model

| Table | Key fields |
|---|---|
| `stores` | id, name, location, opening_hours, owner_id |
| `items` | id, name, category |
| `inventory` | store_id, item_id, status, price, updated_at |
| `reports` | store_id, item_id, user_id, status, created_at |

## 🔄 Development Pipeline

```mermaid
flowchart LR
    P[Plan] --> Q[Design] --> R[Build] --> S[Test] --> T[Deploy] --> U[Feedback]
    U --> P
```

## 🗺️ Roadmap

| Phase | Timeline | Objective | Exit criteria |
|---|---|---|---|
| 0. Validation | Week 1 | Interview 3-5 store owners and 20 students | At least 2 stores agree to participate |
| 1. Design | Week 2 | Wireframes and database schema | Search and update screens finalised |
| 2. Backend | Weeks 3-4 | Database, authentication, search API | Search returns stores by distance |
| 3. Applications | Weeks 5-7 | Shopper app and store dashboard | Store updates appear in the app |
| 4. Pilot | Weeks 8-9 | Test with one hostel and nearby stores | Stores keep updating for 2 weeks |
| 5. Iteration | Week 10+ | Alerts, shopper reports, map view | Ready to expand across campus |

## 🌱 Growth Strategy

| Stage | Audience | Condition to advance |
|---|---|---|
| 1. Hostel | Students of one hostel | Stores update stock reliably |
| 2. Campus | All hostels around the campus | Users return every week |
| 3. Neighbourhood | Residents, families and office workers | New stores join on their own |
| 4. City | Grocery, pharmacy, stationery and hardware | Model works in more than one area |

## ⚠️ Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Store owners forget to update | Start with popular items and one-tap updates |
| Stock data becomes stale | Show update time and mark old entries "Unconfirmed" |
| Inaccurate shopper reports | Require login and multiple confirmations |
| Low store adoption | Begin with the stores closest to the pilot hostel |

## 📊 Success Metrics

- Number of stores updating daily
- Searches per active user
- Accuracy of displayed stock against the actual shelf
- Weekly returning users

## 🤝 Contributing

Contributions are welcome.

1. Open an issue to discuss the proposed change.
2. Fork the repository and create a feature branch.
3. Commit your changes with clear messages.
4. Submit a pull request.

---

<div align="center">

Built by [Shaurya Singhal](https://github.com/Shaurya-Singhal-2006)

</div>