# Business Problem

## Context

Tesla-style EV manufacturers operate across multiple regions and product lines simultaneously. Three groups of stakeholders each need a different — but overlapping — view of the same operational data:

- **Sales Operations**: How many vehicles were delivered, by model and region, and is that trending up or down?
- **Manufacturing / Supply Chain**: Is production tracking demand, or is unsold inventory building up?
- **Infrastructure Planning**: Is charging-station capacity scaling with the fleet each model line puts on the road?

## The Problem

The raw operational export (2,640 rows spanning 2015–2025) answers all of these questions in theory, but not in practice:

- It is a **flat, transactional table** — every insight requires manual filtering, grouping, and re-summing.
- Three different **delivery reporting methods** (Estimated, Interpolated, Official) are mixed in the same column, with no built-in way to see their relative reliability.
- There is no single view that lets a manager compare **deliveries vs. production** side-by-side to catch a supply/demand imbalance early.
- Filtering by region or model requires re-building a pivot or filter from scratch each time, which does not scale for a recurring (e.g., weekly/monthly) reporting cadence.

## Why This Matters

Left unaddressed, this means:

- Reporting cycles take longer than necessary, since each stakeholder re-derives the same aggregates independently.
- Inventory build-up or fulfillment shortfalls could go unnoticed until they compound (excess unsold stock, or under-supplied regions).
- Decisions get made on ad-hoc, non-reproducible calculations rather than a single agreed source of truth.

## Scope of This Project

This project addresses the problem at the **Excel layer** — turning the raw export into a governed Data Model with reusable PivotTables, and surfacing the results in one interactive dashboard that any stakeholder can filter by Region and Model without needing to touch a formula or pivot field list.
