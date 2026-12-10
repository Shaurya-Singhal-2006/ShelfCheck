<div align="center">

# 🛒 ShelfCheck

**Check the shelf before you make the trip.**

A mobile app that shows which stores near you have an item in stock.

![Status](https://img.shields.io/badge/status-planning-blue)
![Mobile](https://img.shields.io/badge/mobile-React%20Native-61dafb)
![Database](https://img.shields.io/badge/database-PostgreSQL%20%2B%20PostGIS-336791)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

[Overview](#-overview) · [Features](#-features) · [App Design](#-app-design) · [Architecture](#-architecture) · [Roadmap](#-roadmap) · [Technical Docs](TECHNICAL.md)

</div>

---

## 📖 Overview

ShelfCheck lets people check whether an item is available at a store near them before travelling there. It launches with one hostel community and expands to campuses, neighbourhoods and cities.

**The problem:** A shopper travels to a distant store for an everyday item, such as butter, and finds it out of stock. The trip is wasted and the store never learns it lost a sale.

**The solution:** The shopper searches for an item and sees which stores within a chosen distance have it, how far each is, the price, and when the stock was last updated. The default search radius is **500 metres** and can be changed from 100 m to 5 km.

| For shoppers | For store owners |
|---|---|
| Fewer wasted trips | Visibility to nearby customers |
| Search within 500 m or any chosen distance | One-tap stock updates |
| Know how recent the information is | Insight into what people search for |

## ✨ Features

### Minimum Viable Product

- **Item search** across nearby stores
- **Adjustable radius:** 500 m by default, with presets of 250 m, 500 m, 1 km, 2 km and 5 km, or a custom slider
- **Stock status:** Available, Low or Out of stock
- **Distance sorting** so the closest store comes first
- **Store dashboard** for quick inventory updates
- **Freshness indicator** showing the last update time

### Planned Enhancements

- Back-in-stock notifications
- Community stock reports
- Time-limited item reservation
- Map view with store pins

## 📱 App Design

### Screens

| Screen | Purpose |
|---|---|
| **Home** | Search bar, radius selector and popular items |
| **Results** | Stores that have the item, sorted by distance |
| **Store Detail** | Opening hours, directions and the store's stock list |
| **Store Dashboard** | Owners update stock with one tap |
| **Login** | Sign in as a shopper or a store owner |

### Wireframes

```
┌─────────────────────────┐     ┌─────────────────────────┐
│  📍 Near you             │     │  ← Butter               │
│                          │     │  Within 500 m · 3 stores │
│  🔍 Search an item...    │     │                          │
│                          │     │  ┌────────────────────┐  │
│  Distance                │     │  │ Sharma General     │  │
│  (250m) [500m] (1km)     │     │  │ 🟢 Available      │  │
│  (2km) (5km)             │     │  │ 120 m · ₹56       │  │
│  ──●─────────────  500 m │     │  │ Updated 10 min ago│  │
│                          │     │  └────────────────────┘  │
│  Popular                 │     │  ┌────────────────────┐  │
│  🧈 Butter   🥛 Milk     │     │  │ Campus Mart        │  │
│  🍞 Bread    🥚 Eggs     │     │  │ 🟡 Low stock      │  │
│                          │     │  │ 340 m · ₹58       │  │
│  [Home] [Saved] [Profile]│     │  └────────────────────┘  │
└─────────────────────────┘     └─────────────────────────┘
         Home                            Results
```

### Stock status colours

| Status | Meaning |
|---|---|
| 🟢 Available | In stock |
| 🟡 Low | A few left |
| 🔴 Out of stock | Not available |
| ⚪ Unconfirmed | Not updated recently |

## 🏗️ Architecture

```mermaid
flowchart LR
    A[React Native app] -->|HTTPS + JWT| B[Node.js API]
    B --> C[(PostgreSQL + PostGIS)]
    D[Store owner dashboard] --> B
    A --> E[Device GPS]
```

### Search flow

1. The app reads the device location.
2. It sends the item name, location and radius (default 500 m) to the API.
3. The database returns stores within that radius that stock the item, sorted by distance.
4. The app shows the results with status, price and update time.

### Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Mobile app | React Native (Expo) + TypeScript | One codebase for Android and iOS |
| Navigation | Expo Router | File-based screens |
| Location | expo-location | Device GPS |
| Backend | Node.js + Express | Simple REST API |
| Database | PostgreSQL + PostGIS | Radius queries on real coordinates |
| Auth | JWT | Separate shopper and owner roles |

## 📁 Repository Layout

| Folder | Contents |
|---|---|
| `mobile/` | React Native (Expo) app |
| `server/` | Node.js API and database scripts |
| `docs/` | Wireframes and design notes |

The full file tree, database schema, API reference and setup steps are in [TECHNICAL.md](TECHNICAL.md).

## 🗺️ Roadmap

| Phase | Timeline | Objective | Exit criteria |
|---|---|---|---|
| 0. Validation | Week 1 | Interview 3-5 store owners and 20 students | At least 2 stores agree to participate |
| 1. Design | Week 2 | Wireframes and database schema | Home and Results screens finalised |
| 2. Backend | Weeks 3-4 | PostgreSQL, auth, search with radius | Search returns stores within 500 m by distance |
| 3. Mobile app | Weeks 5-7 | Home, Results, radius selector, owner dashboard | Store updates appear in the app |
| 4. Pilot | Weeks 8-9 | Test with one hostel and nearby stores | Stores keep updating for 2 weeks |
| 5. Iteration | Week 10+ | Alerts, community reports, map view | Ready to expand across campus |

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
| Inaccurate community reports | Require login and multiple confirmations |
| Low store adoption | Begin with the stores closest to the pilot hostel |
| Location permission denied | Let the shopper enter an area manually |

## 📊 Success Metrics

- Stores updating daily
- Searches per active user
- Accuracy of displayed stock against the actual shelf
- Weekly returning users

## 🤝 Contributing

1. Open an issue to discuss the proposed change.
2. Fork the repository and create a feature branch.
3. Commit your changes with clear messages.
4. Submit a pull request.

---

<div align="center">

Built by [Shaurya Singhal](https://github.com/Shaurya-Singhal-2006)

</div>