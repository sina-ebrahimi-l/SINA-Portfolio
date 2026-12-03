# SILO Pulse

**Status:** Production — Operational  
**Updated:** 2026-12-03

SILO Pulse is an independent, multi-group Telegram Mini App survey, audience intelligence, and analytics platform for the SILO ecosystem.

## What it does

- delivers Persian RTL mobile-first surveys inside Telegram Mini Apps with 8 question types, progress tracking, and optional response editing
- verifies Telegram `initData` signatures server-side and isolates participant identities per survey
- supports both private groups (strict membership verification) and public community groups (automatic public group discovery with ban-list protection)
- provides a private management panel with live Mini App preview and a dedicated **Drafts & Templates** workflow so reusable survey templates can be previewed and published across one or multiple groups
- allows independent single-group or batch multi-group survey closing (removing the group message while preserving all collected responses)
- includes a dedicated **Auto-Pin & Sticky Bottom** control panel with configurable cyclic refresh intervals (`1h`, `6h`, `12h`, `24h`) to keep active surveys visible in busy Telegram groups
- aggregates cross-group results, normalizes broker/entity aliases, and exports UTF-8 BOM CSV reports

## Product approach

SILO Pulse separates **survey lifecycle, group-level publication, and anonymous response analytics** so community polls can run across multiple Telegram communities simultaneously while remaining controllable per group.
