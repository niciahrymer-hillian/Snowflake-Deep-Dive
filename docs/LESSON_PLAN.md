# 📖 Lesson Plan — Snowflake-Deep-Dive

| Field | Value |
|-------|-------|
| Chain | Chain I — Data Engineering Deep Dives |
| Difficulty | Intermediate |
| Prerequisite | None |
| Primary license | GPL v3 |

## What This Project Is

A focused deep dive into Snowflake Deep Dive. The lesson plan covers the topics below; the interactive tour lets you practice the core ideas.

## Learning Objectives

By the end you should be able to explain and apply every topic below.

## Topics Covered

- Architecture: storage (S3-based) vs compute (Virtual Warehouses)
- Virtual Warehouses: sizes, auto-suspend, auto-resume, multi-cluster
- Time Travel: AT, BEFORE, restore, 0–90 day retention
- Zero-copy cloning: CREATE TABLE clone CLONE original
- Fail-safe: 7-day post-Time-Travel protection
- Data sharing across accounts with no ETL
- Snowpark: Python/Java/Scala pushdown execution
- Query result cache (24h)
- Materialized views
- Cost model: compute per second, storage per TB/month
- Snowflake vs Redshift vs BigQuery
- Free 30-day trial setup

## The Interactive Tour (concept diagrams + sql.js examples)

1. **Storage vs Compute — elasticity diagram**
2. **Time Travel — UNDROP, AT timestamp, BEFORE query id**
3. **Zero-copy cloning — CREATE TABLE clone CLONE**
4. **Snowpark — Python in Snowflake compute**

## Build / Study Order

Work top-to-bottom through the Topics Covered list, doing the matching interactive lesson and exercises as you go.

## Common Mistakes to Avoid

None

## Reflection Questions (interview quality)

1. How does separating storage from compute change how you think about cost?
2. When does a larger warehouse not make a query faster?
3. What is the practical use of zero-copy cloning in a development workflow?
4. How would you control spend on a warehouse that several teams share?
5. When is clustering worth defining, and when is it wasted effort?

## Topics to Research (links only)

- https://docs.snowflake.com/
- https://signup.snowflake.com/

## How This Connects Forward

Reinforces the data-engineering and infrastructure work in the rest of the portfolio.

## Git Commit Checklist

- [ ] `docs:` lesson notes as you study each topic
- [ ] `feat:` each exercise/solution committed separately
- [ ] `test:` any verification scripts
- [ ] One concept per commit, conventional commit format
