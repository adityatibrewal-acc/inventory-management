# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System — full-stack demo with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
- **vue-expert**: **MANDATORY** for creating or significantly modifying any `.vue` file
- **code-reviewer**: Use after writing significant code
- **Explore**: Use for codebase exploration and pattern searches
- **general-purpose**: Use for complex multi-step tasks

### Skills
- **backend-api-test**: Use when writing or modifying tests in `tests/backend/`

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for all GitHub operations
  - Exception: local branches — use `git checkout -b` directly
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Frontend: `http://localhost:3000` | API: `http://localhost:8001`

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI + Pydantic v2 (port 8001)
- **Data**: JSON files in `server/data/` loaded at startup via `server/mock_data.py` (in-memory, no persistence)

## Commands

```bash
# Backend
cd server && uv run python main.py

# Frontend
cd client && npm install && npm run dev

# One-command startup (both servers)
./scripts/start.sh
./scripts/stop.sh

# Backend tests (run from repo root)
cd tests && uv run pytest -v

# Single test file
cd tests && uv run pytest backend/test_inventory.py -v

# Single test
cd tests && uv run pytest backend/test_orders.py::TestOrderEndpoints::test_filter_by_status -v

# With coverage
cd tests && uv run pytest --cov=../server --cov-report=html

# Frontend build
cd client && npm run build
```

No lint or format tooling is configured (no ESLint, Prettier, Black, or Ruff).

## Architecture

### Data Flow
```
Vue component (watch filters) → useFilters composable (singleton refs)
  → api.js (axios, URLSearchParams) → FastAPI endpoint
  → apply_filters() + filter_by_month() → in-memory mock data
  → Pydantic response model → JSON
```

### Frontend (`client/src/`)
- **Views** (`views/*.vue`): 7 full-page components — Dashboard, Inventory, Orders, Demand, Spending, Reports, Backlog
- **Components** (`components/`): FilterBar, modals (ProductDetailModal, InventoryDetailModal, BacklogDetailModal, CostDetailModal, ProfileMenu, TasksModal, LanguageSwitcher, ProfileDetailsModal)
- **Composables** (`composables/`):
  - `useFilters.js` — singleton filter state (4 refs: selectedPeriod, selectedLocation, selectedCategory, selectedStatus); shared across all views; maps `selectedLocation→warehouse`, `selectedPeriod→month` for API calls
  - `useAuth.js` — authentication state
  - `useI18n.js` — locale switching (EN/JA); strings in `locales/en.js` and `locales/ja.js`
- **`api.js`**: Centralized axios client; all filter params optional (skipped when value is `'all'`)
- **`App.vue`**: Root layout, global navigation, and all shared CSS/design tokens
- **`utils/currency.js`**: Number/currency formatting helpers

### Backend (`server/`)
- **`main.py`**: All endpoints in a single file (read-only; no POST/PUT/DELETE)
- **`mock_data.py`**: Loads JSON files from `server/data/` at import time
- **`generate_data.py`**: Script to regenerate mock JSON data

### Filter System
The 4 global filters (Time Period, Warehouse, Category, Order Status) flow from `useFilters` → `api.js` query params → FastAPI:
- `apply_filters(data, warehouse, category, status)` — chainable, case-insensitive, skips `'all'`
- `filter_by_month(data, month)` — handles individual months (`2025-01`) and quarters (`Q1-2025`)
- **Inventory has no time dimension** — month filter does not apply to `/api/inventory`

### Testing (`tests/backend/`)
- 51 tests across 4 files using FastAPI **TestClient** (no live server needed)
- `conftest.py` provides `client` fixture and sample data fixtures
- No mocking — tests use actual in-memory data

## API Endpoints
- `GET /api/inventory` — filters: warehouse, category
- `GET /api/orders` — filters: warehouse, category, status, month
- `GET /api/dashboard/summary` — all filters
- `GET /api/demand`, `/api/backlog` — no filters
- `GET /api/spending/summary|monthly|categories|transactions`
- `GET /api/reports/quarterly`, `/api/reports/monthly-trends`
- `GET /api/inventory/{item_id}`, `GET /api/orders/{order_id}` — 404 on missing

## Code Style
- Always document non-obvious logic changes with comments

## Common Pitfalls
1. Use unique keys in `v-for` — use `sku`, `month`, `id`, etc., never `index`
2. Validate dates before calling `.getMonth()` (data may have null dates)
3. Update Pydantic response models when changing JSON data structure
4. Inventory endpoints ignore `month` filter (no time dimension in inventory data)
5. Revenue goals: $800K/month (single month), $9.6M YTD (all months)
6. All data is read-only in-memory; restart the server to reload JSON files

## Design System
- Colors: Slate/gray (`#0f172a`, `#64748b`, `#e2e8f0`)
- Status colors: green (delivered) / blue (shipped) / yellow (processing) / red (backordered)
- Charts: Custom SVG; layouts use CSS Grid
- No emojis in UI
