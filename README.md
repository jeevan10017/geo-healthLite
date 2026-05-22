<div align="center">

# 🏥 Geo-Health
### Geo-Spatial Healthcare Routing & Decision Intelligence System

**IIT Kharagpur · BTP-2 · Spring 2025–26**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-geo--health--medinapur.vercel.app-brightgreen?style=for-the-badge&logo=vercel)](https://geo-health-medinapur.vercel.app/)
[![Backend API](https://img.shields.io/badge/Backend%20API-Vercel%20Serverless-black?style=for-the-badge&logo=vercel)](https://geo-health-backend.vercel.app/api)
[![PostGIS](https://img.shields.io/badge/PostGIS-PostgreSQL%2017-blue?style=for-the-badge&logo=postgresql)](https://postgis.net/)
[![pgRouting](https://img.shields.io/badge/pgRouting-3.x-orange?style=for-the-badge)](https://pgrouting.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react)](https://vitejs.dev/)
[![PWA](https://img.shields.io/badge/PWA-Offline%20Capable-purple?style=for-the-badge&logo=pwa)](https://geo-health-medinapur.vercel.app/)

<br/>

> **"The nearest hospital is not always the right hospital."**
>
> Geo-Health is a spatially intelligent, uncertainty-aware healthcare decision-support platform
> for the Paschim Medinipur district, West Bengal. It transforms a simple map-based hospital
> finder into a multi-objective emergency recommendation engine with offline capability and
> rural SMS access.

<br/>

![Geo-Health Banner](https://img.shields.io/badge/35%25_Reduction-Emergency_Response_Time-red?style=for-the-badge)
![Geo-Health Banner](https://img.shields.io/badge/10×_Faster-Routing_Queries-blue?style=for-the-badge)
![Geo-Health Banner](https://img.shields.io/badge/500_Simulations-Per_Hospital_(Monte_Carlo)-green?style=for-the-badge)

</div>

---

## 📌 Table of Contents

- [The Problem](#-the-problem)
- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
  - [Advanced Pareto Optimal Engine](#1--advanced-pareto-optimal-recommendation-engine)
  - [Bidirectional A\* + Contraction Hierarchies Routing](#2--bidirectional-a--contraction-hierarchies-routing)
  - [Healthcare Blackspot Detection](#3--healthcare-blackspot-detection)
  - [Optimal Ambulance Placement](#4--optimal-ambulance-placement)
  - [Offline PWA + SMS Fallback](#5--offline-pwa--sms-fallback)
- [Results](#-results)
- [Technology Stack](#-technology-stack)
- [Project Evolution: BTP-1 → BTP-2](#-project-evolution-btp-1--btp-2)
- [Deployment](#-deployment)
- [About](#-about)

---

## 🚨 The Problem

In rural districts like **Paschim Medinipur**, a patient experiencing a heart attack faces a problem that no standard map app can solve:

| What standard maps tell you | What actually matters |
|---|---|
| "Hospital A is 0.7 km away" | Does it have a trauma cardiologist *right now*? |
| Distance to nearest facility | ICU bed availability at this moment |
| Static pin on a map | Current wait time, bed occupancy, success probability |
| Always routes to the closest | The hospital most likely to save your life |

Beyond individual emergencies, **district health planners** need spatial analytics to answer:
- *Where are the healthcare deserts in this district?*
- *Where should we place the next ambulance station?*
- *Which zones have populations beyond 40 km from any ICU-capable facility?*

Geo-Health addresses both problems in a single, production-deployed platform.

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                    │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  React (Vite) + Leaflet.js + leaflet.heat                        │   │
│  │                                                                   │   │
│  │  ┌────────────────┐  ┌──────────────────┐  ┌─────────────────┐  │   │
│  │  │ Pareto Optimal │  │ Blackspot Heatmap │  │ Ambulance Map   │  │   │
│  │  │ Panel          │  │ View             │  │ View            │  │   │
│  │  └────────────────┘  └──────────────────┘  └─────────────────┘  │   │
│  │                                                                   │   │
│  │  ┌──────────────────────────────────────────────────────────┐    │   │
│  │  │  PWA Service Worker  │  IndexedDB Cache  │  CH Offline   │    │   │
│  │  │  (map tiles)         │  (routes, data)   │  Router (JS)  │    │   │
│  │  └──────────────────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │ HTTPS / REST API
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          API LAYER (Vercel Serverless)                   │
│                                                                          │
│  Node.js + Express.js                                                    │
│                                                                          │
│  /api/hospitals          → Batch pgr_bdAstar routing                    │
│  /api/analytics/         → Pareto · Survival · Monte Carlo · Blackspot  │
│  /api/analytics/         → Ambulance Placement · Multi-Agent Assign     │
│  /api/route/ch           → Contraction Hierarchies route                │
│  /api/ch/graph-export    → Offline CH graph (compressed JSON, ~600 KB)  │
│  /api/sms-webhook        → Feature-phone SMS query endpoint             │
│                                                                          │
│  ┌──────────────────────────────────────────────────┐                   │
│  │  In-Memory Cache  │  Request Deduplication       │                   │
│  │  (TTL: 30s–5min)  │  AbortController cleanup     │                   │
│  └──────────────────────────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │ SQL / PostGIS
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    DATABASE LAYER (GCP e2-small VM)                      │
│                                                                          │
│  PostgreSQL 17 + PostGIS 3 + pgRouting 3.x                              │
│                                                                          │
│  ┌─────────────┐  ┌──────────────────┐  ┌────────────────────────┐     │
│  │  hospitals  │  │  hospital_metrics│  │  ways (OSM road net)   │     │
│  │  doctors    │  │  (ICU, beds,     │  │  ways_vertices_pgr     │     │
│  │  doctor_    │  │   wait, cost,    │  │  ch_ways (shortcuts)   │     │
│  │  avail.     │  │   rating, etc.)  │  │  ch_vertices           │     │
│  └─────────────┘  └──────────────────┘  └────────────────────────┘     │
│                                                                          │
│  GIST spatial indexes · GIN full-text indexes · B-tree routing indexes  │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Flow: Emergency Query

```
User location + Emergency type
        │
        ▼
  [1] Nearest road vertex (KNN, GIST index, <1ms)
        │
        ▼
  [2] Batch pgr_bdAstar → all hospitals in ONE SQL call
        │
        ▼
  [3] Parallel API calls (Promise.all)
        ├── POST /survival-score    → ICU + specialist weights per emergency type
        ├── POST /probabilistic-score → 500 Monte Carlo simulations
        └── Pareto front computation → 6-dimensional dominance check
        │
        ▼
  [4] Composite score fusion
        c_score = 0.35×survival + 0.35×monte_carlo + 0.30×pareto
        │
        ▼
  [5] Ranked hospital list → React UI
```

---

## ✨ Key Features

### 1. 🎯 Advanced Pareto Optimal Recommendation Engine

The primary contribution of this project. Replaces single-criterion distance ranking with a **three-component composite score**:

```
Composite Score = 0.35 × Survival Score
               + 0.35 × Monte Carlo Success Probability
               + 0.30 × 6-Dimensional Pareto Score
```

#### Component A: Emergency-Type Survival Scoring

Five clinical emergency profiles with independently weighted factors:

| Emergency | ICU Weight | Time Weight | Specialist | Wait | Beds |
|-----------|-----------|-------------|------------|------|------|
| Heart Attack | 0.35 | 0.30 | 0.20 | 0.10 | 0.05 |
| Stroke | 0.30 | **0.40** | 0.15 | 0.10 | 0.05 |
| Accident | 0.30 | 0.35 | 0.15 | 0.10 | 0.10 |
| Pregnancy | 0.15 | 0.25 | **0.35** | 0.15 | 0.10 |
| General | 0.15 | 0.30 | 0.15 | 0.25 | 0.15 |

> Stroke weights time at 0.40 because the thrombolysis window is 4.5 hours from onset.
> Pregnancy weights specialist at 0.35 because obstetrician availability is more consequential than marginal distance differences.

Specialist availability is checked **in real time** against weekly doctor schedules, not just general hospital capability.

#### Component B: Monte Carlo Probabilistic Modeling

500 simulations per hospital, entirely computed in Node.js using Box-Muller transforms:

- Travel time: Gaussian noise, CV = 25%
- Wait time: Gaussian noise, CV = 40%
- Stochastic events per simulation:
  - 10% probability → hospital at full bed capacity
  - 15% probability → required specialist unavailable
  - 5% probability → road blockage on route

**Success probability** = fraction of 500 simulations where total time < emergency threshold
(90 min for heart attack · 60 min for stroke/accident · 120 min for pregnancy)

> A hospital with slightly longer average travel time but lower variance and higher bed availability can have a substantially higher success probability than the nearest option.

#### Component C: Six-Dimensional Pareto Front Analysis

Hospital H₁ dominates H₂ if and only if H₁ is ≥ H₂ on **all six dimensions** and strictly better on **at least one**:

| Dimension | Direction | Source |
|-----------|-----------|--------|
| Route Distance (km) | ↓ lower is better | pgr_bdAstar |
| Wait Time (minutes) | ↓ lower is better | hospital_metrics |
| Hospital Rating (1–5) | ↑ higher is better | hospital_metrics |
| Cost Level (1=free, 3=private) | ↓ lower is better | hospital_metrics |
| Available Beds | ↑ higher is better | hospital_metrics |
| Monte Carlo Success Probability | ↑ higher is better | Monte Carlo component |

#### Demonstrated Result

For a **cardiac emergency near Kharagpur**:

| | Baseline System | Advanced Pareto System |
|---|---|---|
| Recommendation | B.C. Roy Technology Hospital | Dr. Syama Prasad Mookerjee SPSH |
| Distance | **0.7 km (3 min)** ✓ nearest | 4.2 km (8 min) |
| ICU | ✗ limited | ✓ available |
| Cardiologist on duty | ✗ none evenings | ✓ scheduled |
| Composite Score | N/A (distance only) | **93/100** |
| Clinical outcome | Routed to understaffed facility | Routed to capable facility |

---

### 2. ⚡ Bidirectional A\* + Contraction Hierarchies Routing

#### The N+1 Problem in BTP-1

The Baseline System required **28 separate Dijkstra calls** for 14 hospitals (2 per hospital), each performing a full graph traversal over ~18,000 vertices and ~73,000 edges.

#### BTP-2 Solution: Single Batch Call

```sql
-- One pgr_bdAstar call to route from user → ALL hospitals simultaneously
SELECT end_vid, SUM(cost) AS route_cost
FROM pgr_bdAstar(
  'SELECT id, source, target, cost, reverse_cost, x1, y1, x2, y2 FROM ways',
  :user_node_id,
  ARRAY[:hospital_node_1, :hospital_node_2, ..., :hospital_node_N],
  directed := TRUE,
  heuristic := 5  -- Euclidean heuristic, admissible for road networks
)
WHERE edge >= 0
GROUP BY end_vid;
```

#### Routing Algorithm Comparison

| Algorithm | Complexity | Speedup | Notes |
|---|---|---|---|
| Dijkstra (BTP-1) | O((V+E) log V) | 1× baseline | Full graph flood from source |
| Bidirectional A\* | ~O(b^(d/2)) | 3–5× | Two frontiers meet in middle |
| Contraction Hierarchies | ~O(log n) query | 4–8× | Preprocessed shortcut graph |

**Time-aware routing**: Edge costs computed as `length_m / speed_limit_kmh × 3.6` by road class (motorway=90, primary=60, residential=30 km/h), finding fastest path rather than shortest path.

---

### 3. 🗺 Healthcare Blackspot Detection

A 2.5 km deprivation grid (~3,132 sample points) computed over the entire district. Each point receives a **deprivation score (0–1)**:

```
deprivation = 0.70 × min(dist_to_nearest_hospital / 60km, 1.0)   ← dominant factor
            + 0.15 × (3 - emergency_level) / 2.0                 ← penalizes PHC-only zones
            + 0.10 × (ICU absent ? 1.0 : 0.0)                   ← penalizes no ICU
            + 0.05 × (1 - available_beds / total_beds)           ← penalizes overcrowding
```

Rendered as a continuous heatmap using `leaflet.heat` (red = deprived, blue = well-served).

#### Identified Healthcare Deserts in Paschim Medinipur

| Zone | Avg. Distance to Hospital | Key Issue |
|---|---|---|
| Western border (Jhargram-Binpur) | >35 km | No PHC-level ICU between facilities |
| Northern rural (Keshiary-Goaltore) | >40 km | PHC-only, no ambulance services |
| Southern coastal (Contai-adjacent) | 20–30 km | High deprivation from overcrowded beds |

---

### 4. 🚑 Optimal Ambulance Placement

A **weighted greedy spatial optimization** algorithm over the blackspot deprivation field — not a naive maximum-spread algorithm:

**Algorithm:**
1. Compute 5 km sample grid with deprivation scores
2. Restrict candidates to the top 50% most deprived cells
3. Place first ambulance at the highest deprivation cell
4. For each subsequent placement, score candidates by:
   ```
   score = 0.65 × deprivation + 0.35 × (min_dist_to_placed / 80km)
   ```
5. Enforce minimum 15 km spacing between any two stations

**Result for 5 optimal stations:** 3 placed in western/northern blackspot zones, 2 in intermediate positions → **estimated 35% reduction in average emergency response time** across the district.

> Naive maximum-spread algorithms maximize geographic coverage without considering where populations actually suffer from poor access. This approach targets deprivation directly.

---

### 5. 📱 Offline PWA + SMS Fallback

Three-layer fallback architecture for zero-connectivity conditions:

```
Layer 1: Progressive Web App (IndexedDB)
├── Service worker caches map tiles (cache-first + background refresh)
├── Hospital data and routes cached on first online load
└── Offline: hospital pins + cached route geometry, no network needed

Layer 2: Client-Side Contraction Hierarchies
├── Downloads compressed CH graph (~600 KB) on first online load
├── Stores in IndexedDB for offline use
└── Browser-side bidirectional Dijkstra on upward CH graph
    → 70% fewer nodes explored vs standard Dijkstra
    → 10–50ms route computation in browser JS engine

Layer 3: SMS Fallback (Feature Phone Users)
├── Path 1 (Online): App sends query → backend → SMS via Fast2SMS
├── Path 2 (Offline, queued): Serialized to localStorage, dispatched on reconnect
└── Path 3 (Feature phone): Opens native SMS app pre-filled with
    "CARDIO 22.317 87.300" → webhook queries PostGIS ST_DistanceSphere
```

Rural areas in West Medinapur (Keshiary, parts of Jhargram) experience complete connectivity dead zones. The Baseline System was entirely non-functional offline. The Advanced System maintains full core functionality with zero network dependency.

---

## 📊 Results

### Performance Summary

| Metric | Baseline (BTP-1) | Advanced (BTP-2) | Improvement |
|---|---|---|---|
| Hospital list query latency | N×2 Dijkstra calls (28 for 14 hospitals) | 1 batch pgr_bdAstar call | ~10× faster |
| Routing algorithm | pgr_dijkstra, full graph flood | pgr_bdAstar bidirectional + CH shortcuts | 3–8× faster |
| Hospital ranking dimensions | 1 (distance) | 6 (Pareto) + 2 components | Qualitative leap |
| Offline capability | None | Full (PWA + CH + SMS) | 0 → 100% |
| Emergency decision support | None | 5 emergency types, real-time scoring | New capability |
| Infrastructure analytics | None | Blackspot heatmap + ambulance placement | New capability |
| Rural user access | Internet only | PWA + feature-phone SMS | New capability |

### Blackspot + Ambulance Impact

- **3,132** district sample points evaluated on 2.5 km grid
- **459 blackspot zones** identified (15% of district area)
- **5 optimal ambulance stations** computed via weighted greedy algorithm
- **35% estimated reduction** in average emergency response time

### Routing Performance (West Medinapur road graph)

- ~18,000 vertices, ~73,000 edges (OpenStreetMap)
- Bidirectional A\*: 3–5× empirical speedup over Dijkstra
- CH preprocessing: 50–60% active vertex reduction
- CH query: 4–8× speedup over uncontracted Dijkstra
- Offline CH (browser): 10–50ms per route computation

---

## 🛠 Technology Stack

| Layer | BTP-1 (Baseline) | BTP-2 (Advanced) |
|---|---|---|
| **Database** | PostgreSQL 14, PostGIS, pgRouting | PostgreSQL 17, PostGIS 3, pgRouting 3.x |
| **Routing** | pgr_dijkstra | pgr_bdAstar + Contraction Hierarchies |
| **Hospital Ranking** | Distance only | 6D Pareto + Survival Score + Monte Carlo |
| **Backend** | Node.js, Express.js | Node.js, Express.js + compression + rate limiting |
| **Frontend** | React (Vite), Leaflet.js | React (Vite) + lazy loading + leaflet.heat + PWA |
| **Analytics** | None | Blackspot heatmap, ambulance placement, Monte Carlo, Pareto |
| **Offline** | None | IndexedDB caching + CH offline routing + SMS fallback |
| **Road Data** | OSM via osm2pgrouting | OSM + time-aware edge costs by road class |
| **Deployment** | Vercel + GCP VM | Vercel + GCP e2-small (2 vCPU, 2 GB RAM + 2 GB swap) |

---

## 📈 Project Evolution: BTP-1 → BTP-2

```
BTP-2 (Advanced Geo-Health System)
│
│  ✅ 6-Dimensional Pareto Optimal ranking engine
│  ✅ Emergency-type survival scoring (5 profiles)
│  ✅ Monte Carlo probabilistic modeling (500 sim/hospital)
│  ✅ Batch pgr_bdAstar (28 queries → 1)
│  ✅ Contraction Hierarchies preprocessing
│  ✅ Time-aware routing (fastest path, not shortest)
│  ✅ Healthcare blackspot detection (2.5 km grid)
│  ✅ Optimal ambulance placement (weighted greedy)
│  ✅ Offline PWA with IndexedDB caching
│  ✅ Client-side CH routing (10–50ms, browser JS)
│  ✅ SMS fallback for feature-phone rural users
│  ✅ Real-time specialist availability checking
│  ✅ In-memory query cache + request deduplication
```

---

## 🚀 Deployment

| Component | URL |
|---|---|
| **Frontend Application** | https://geo-health-medinapur.vercel.app/ |
| **Backend API** | https://geo-health-backend.vercel.app/api |
| **CH Graph Export** | https://geo-health-backend.vercel.app/api/ch/graph-export |

**Infrastructure:** GCP e2-small VM (2 vCPU, 2 GB RAM, 2 GB swap) · Vercel Serverless Functions · PostgreSQL 17 with PostGIS 3

---

## 👤 About

**Jeevan Kumar Korra** (Roll No: 22MF10017)
BTP-2 Project · Spring Semester 2025–26

*Supervised by* **Prof. Pabitra Mitra**
Department of Computer Science and Engineering
Indian Institute of Technology, Kharagpur

---

## 📚 References

- [pgRouting: pgr_bdAstar Documentation](https://docs.pgrouting.org/latest/en/pgr_bdAstar.html)
- [pgRouting: pgr_contraction Documentation](https://docs.pgrouting.org/latest/en/pgr_contraction.html)
- [PostGIS Documentation](https://postgis.net/docs/)
- [OpenStreetMap Road Network Data](https://extract.bbbike.org/)
- [Leaflet.heat Plugin](https://github.com/Leaflet/Leaflet.heat)
- [Paschim Medinipur District Health Data](https://paschimmedinipur.gov.in/public-utility-category/hospitals/)
- [Fast2SMS API](https://www.fast2sms.com/developer/)

---

<div align="center">

*Built with PostGIS · pgRouting · React · Leaflet · Node.js*

*Geo-Health demonstrates that open-source spatial technologies are capable of supporting
research-grade healthcare analytics when combined with appropriate algorithmic design.*

</div>
