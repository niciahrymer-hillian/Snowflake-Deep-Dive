# ❄️ Snowflake-Deep-Dive
### Storage/compute separation, Time Travel, zero-copy cloning, Snowpark.

![Deep%20Dive](https://img.shields.io/badge/Deep%20Dive-0EA5E9?style=for-the-badge) ![GPL%20v3](https://img.shields.io/badge/GPL%20v3-blue?style=for-the-badge) ![AGPL%20v3](https://img.shields.io/badge/AGPL%20v3-blue?style=for-the-badge)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🔗 Repo](https://github.com/niciahrymer-hillian/Snowflake-Deep-Dive)

```
Snowflake-Deep-Dive
  └─ lesson plan + interactive tour + exercises
```

<!-- SCREENSHOT PLACEHOLDER:
     docs/screenshots/overview.png — add when this project is built out
-->

## Why This Was Built

Snowflake is the dominant cloud warehouse at enterprises. Its architecture (separated storage/compute) and features (Time Travel, cloning) are common interview ground.

## Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| See lesson plan | — | tools introduced in the tour |

## What This Covers

1. Storage vs Compute — elasticity diagram
2. Time Travel — UNDROP, AT timestamp, BEFORE query id
3. Zero-copy cloning — CREATE TABLE clone CLONE
4. Snowpark — Python in Snowflake compute

## Project Structure

```
Snowflake-Deep-Dive/
├── README.md
├── docs/
│   ├── LESSON_PLAN.md          ← full learning guide
│   ├── interactive/index.html  ← split-panel tour (concept diagrams + sql.js examples)
│   └── screenshots/
├── exercises/
├── LICENSE-GPL
└── LICENSE-AGPL
```

## Getting Started

```bash
git clone https://github.com/niciahrymer-hillian/Snowflake-Deep-Dive.git
cd Snowflake-Deep-Dive
open docs/interactive/index.html   # macOS (xdg-open on Linux)
# then read docs/LESSON_PLAN.md and work the exercises
```

## Chain Navigation

Part of **Chain I — Data Engineering Deep Dives** in the [Post-Bootcamp-Challenge](https://github.com/niciahrymer-hillian/Post-Bootcamp-Challenge) portfolio.

---

Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
