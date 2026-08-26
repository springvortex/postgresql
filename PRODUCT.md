# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Jekyll static site, vanilla HTML/CSS/JavaScript, deployed by GitHub Pages. The repository contains the existing build workflow, popular-post generation, asset pipeline, and site checks; no framework migration is part of this product.

## Users

zjc and developers who build or operate PostgreSQL-backed systems. They need practical guidance on SQL, data types, index selection, statistics and query plans, MVCC and VACUUM, WAL, locks, replication, high availability, JSONB and GIS workloads, security, tuning, and troubleshooting.

## Product Purpose

PostgreSQL 零基础实战指南 is a focused reading room for advanced relational database practice. It turns a 33-chapter guide into durable, searchable articles. Success means a reader can move from a query, workload, or operational concern to an index, planner, storage, replication, or governance decision.

## Positioning

The site explains PostgreSQL as a coherent database platform. SQL semantics, planner statistics, index families, MVCC maintenance, WAL durability, replication, and extension ecosystem are treated as connected engineering choices.

## Operating Context

Content covers PostgreSQL fundamentals, setup, SQL, advanced SQL, data types, tables and constraints, execution plans, B-Tree and HASH indexes, GIN and GiST, BRIN and SP-GiST, statistics, query optimization, partitioning, transactions and isolation, MVCC, WAL, VACUUM, locks and wait events, Buffer Manager, background processes, physical and logical replication, high availability, extensions, JSONB and GIS practice, tuning, monitoring and troubleshooting, security, backup and recovery, MySQL comparison, project practice, interviews, and a quick-reference appendix. Readers often need SQL, execution plans, parameter tables, maintenance procedures, and architecture notes together.

## Capabilities and Constraints

- Preserve existing Jekyll routes and article behavior.
- Preserve primary Chinese navigation labels and article content.
- Keep desktop popular articles and recommended reading.
- Keep search, categories, bookmarks, about, RSS, PWA, and social sharing behavior.
- Keep the GitHub Pages build compatible; avoid a framework or heavy runtime dependency.
- Keep `/postgresql` as the stable base path.

## Brand Commitments

Site name is PostgreSQL 零基础实战指南. Default author is zjc. The site language is primarily Chinese. The logo, favicon, and precise database-platform visual language are part of the brand.

## Evidence on Hand

- 34 Markdown articles under `_posts/`, organized by year/month/day.
- Article dates run from 2026-01-01 through 2026-02-03.
- Chapters span SQL, indexing, planner behavior, concurrency and storage, replication and availability, extensions, operations, practice, interviews, and a quick-reference appendix.
- Existing logo, favicon, search index, RSS, and PWA assets are present.
- No testimonials, customer claims, or commercial metrics are available; none may be invented.

## Product Principles

1. Planner evidence and workload intent are explained together.
2. SQL, execution plans, maintenance procedures, and parameter tables remain first-class content.
3. Durability, concurrency, indexing, and replication form one platform story.
4. Navigation and recommended reading should support continuous diagnosis.
5. Performance and accessibility constrain every visual decision.
