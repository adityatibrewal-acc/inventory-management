---
name: saas-sidebar-redesign
description: Redesigns the Vue 3 app UI into a modern SaaS-style interface with a vertical navigation sidebar on the left instead of a top nav bar, consistent spacing, and a polished professional look.
---

# SaaS Sidebar Redesign Skill

This skill transforms the current horizontal top-nav layout in `client/src/App.vue` into a modern SaaS-style vertical sidebar layout. The sidebar sits on the left, contains all navigation and user controls, and the main content area occupies the rest of the viewport.

**MANDATORY**: Delegate ALL `.vue` file changes to the `vue-expert` agent.

---

## What This Skill Does

Transforms the layout from:
```
[ Top Nav Bar (logo | nav tabs | lang | profile) ]
[ Filter Bar                                      ]
[ Main Content                                    ]
```

Into:
```
[ Sidebar | Content Area           ]
[  Logo   | Filter Bar             ]
[  Nav    | Page Content (router)  ]
[  Lang   |                        ]
[  Profile|                        ]
```

---

## Files to Modify

- **`client/src/App.vue`** — Primary file. Restructure template layout and rewrite CSS for sidebar.
- No other files need changes. All view components, composables, and the router remain untouched.

---

## Step-by-Step Instructions for vue-expert

### Step 1: Read the current App.vue

Read `client/src/App.vue` in full before making changes. Understand:
- The existing template structure (`.app > .top-nav + FilterBar + .main-content`)
- All existing global CSS classes used by views (`.card`, `.badge`, `.stat-card`, `.table-container`, etc.) — **these must not be modified**
- The `<script>` section (task management logic) — **this must not be modified**

### Step 2: Rewrite the template in App.vue

Replace the current template with this structure. Keep all event bindings and props on `ProfileMenu`, `TasksModal`, and `ProfileDetailsModal` exactly as they are:

```vue
<template>
  <div class="app">

    <!-- Left Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-logo">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav">
        <router-link to="/" :class="{ active: $route.path === '/' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
          <span>{{ t('nav.overview') }}</span>
        </router-link>
        <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
          <span>{{ t('nav.inventory') }}</span>
        </router-link>
        <router-link to="/orders" :class="{ active: $route.path === '/orders' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/></svg>
          <span>{{ t('nav.orders') }}</span>
        </router-link>
        <router-link to="/spending" :class="{ active: $route.path === '/spending' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
          <span>{{ t('nav.finance') }}</span>
        </router-link>
        <router-link to="/demand" :class="{ active: $route.path === '/demand' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
          <span>{{ t('nav.demandForecast') }}</span>
        </router-link>
        <router-link to="/reports" :class="{ active: $route.path === '/reports' }">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="18" y="3" width="4" height="18"/><rect x="10" y="8" width="4" height="13"/><rect x="2" y="13" width="4" height="8"/></svg>
          <span>Reports</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- Main Area -->
    <div class="content-area">
      <div class="content-topbar">
        <FilterBar />
      </div>
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>
```

### Step 3: Replace the layout CSS in App.vue

Find the CSS block that starts with `.app {` and ends before `.page-header {`. Replace ONLY those layout rules (`.app`, `.top-nav`, `.nav-container`, `.logo`, `.subtitle`, `.nav-tabs`, `.nav-tabs a`, `.main-content`) with the sidebar layout CSS below.

**Do not touch** any CSS after `.main-content` (`.page-header`, `.stats-grid`, `.stat-card`, `.card`, `.table-container`, `table`, `.badge`, etc.) — those are shared global styles used by all views.

Replace the layout section with:

```css
/* ── Root Layout ───────────────────────────────────────── */
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}

/* ── Sidebar ────────────────────────────────────────────── */
.sidebar {
  width: 220px;
  flex-shrink: 0;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  z-index: 200;
  overflow: hidden;
}

.sidebar-logo {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
}

.sidebar-logo h1 {
  font-size: 0.9rem;
  font-weight: 700;
  color: #f1f5f9;
  letter-spacing: -0.01em;
  line-height: 1.3;
}

.sidebar-subtitle {
  display: block;
  font-size: 0.7rem;
  color: #64748b;
  font-weight: 400;
  margin-top: 3px;
}

/* ── Sidebar Navigation ─────────────────────────────────── */
.sidebar-nav {
  flex: 1;
  padding: 0.75rem 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 2px;
  overflow-y: auto;
}

.sidebar-nav a {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.5rem 0.75rem;
  border-radius: 6px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.825rem;
  font-weight: 500;
  transition: background 0.15s ease, color 0.15s ease;
}

.sidebar-nav a svg {
  flex-shrink: 0;
  opacity: 0.7;
}

.sidebar-nav a:hover {
  background: rgba(255, 255, 255, 0.06);
  color: #e2e8f0;
}

.sidebar-nav a:hover svg {
  opacity: 1;
}

.sidebar-nav a.active {
  background: #2563eb;
  color: #ffffff;
}

.sidebar-nav a.active svg {
  opacity: 1;
}

/* ── Sidebar Footer ─────────────────────────────────────── */
.sidebar-footer {
  padding: 0.875rem 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

/* ── Content Area ───────────────────────────────────────── */
.content-area {
  flex: 1;
  margin-left: 220px;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-width: 0;
}

.content-topbar {
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  position: sticky;
  top: 0;
  z-index: 100;
}

/* ── Main Content ───────────────────────────────────────── */
.main-content {
  flex: 1;
  padding: 1.5rem 2rem;
}
```

### Step 4: Update LanguageSwitcher and ProfileMenu for dark sidebar

The sidebar footer has a dark (`#0f172a`) background. The `LanguageSwitcher` and `ProfileMenu` components likely have light-background styles. They should still render correctly because they use their own scoped styles — do not modify those components.

If any text in the footer is invisible (dark on dark), add targeted overrides in App.vue's global `<style>` block:

```css
/* Sidebar footer overrides for dark background */
.sidebar-footer .language-switcher button,
.sidebar-footer .profile-trigger {
  color: #94a3b8;
}
.sidebar-footer .language-switcher button:hover,
.sidebar-footer .profile-trigger:hover {
  color: #e2e8f0;
  background: rgba(255, 255, 255, 0.06);
}
```

### Step 5: Verify layout integrity

After making changes, check these things visually (use Playwright MCP tools against `http://localhost:3000`):

1. Sidebar is 220px wide on the left, dark background, full viewport height
2. Nav links are vertical with icons and labels; active link is blue
3. Content area fills the remaining width to the right of the sidebar
4. FilterBar appears in the white topbar above the page content
5. All 6 routes navigate correctly (Dashboard, Inventory, Orders, Finance, Demand, Reports)
6. ProfileMenu and LanguageSwitcher are visible in the sidebar footer
7. Modals (ProfileDetailsModal, TasksModal) still open correctly
8. No horizontal scrollbar on the page
9. Page content cards, tables, badges, stat cards all look correct (global CSS untouched)

---

## Design Tokens Reference

These are the existing colors from App.vue — reuse them, do not introduce new values:

| Token | Value | Usage |
|---|---|---|
| Dark slate | `#0f172a` | Sidebar background |
| Active blue | `#2563eb` | Active nav item |
| Body gray | `#f8fafc` | Page background |
| Border | `#e2e8f0` | Dividers, card borders |
| Text primary | `#0f172a` / `#1e293b` | Headings |
| Text secondary | `#64748b` | Labels, secondary text |
| Sidebar text | `#94a3b8` | Inactive nav items |
| White | `#ffffff` | Topbar, cards |

---

## FilterBar Component Notes

`FilterBar.vue` uses scoped styles with `.filter-bar` as its root class. Moving it from below `.top-nav` into `.content-topbar` requires no changes to the component itself — just move the `<FilterBar />` tag in the template. The component will inherit its own scoped padding/styling.

---

## What NOT to Change

- `<script>` section in App.vue — task management logic is untouched
- Any CSS after `.main-content` in App.vue — these are shared global styles
- `FilterBar.vue`, `ProfileMenu.vue`, `LanguageSwitcher.vue` — no component changes
- `client/src/main.js` — router config is unchanged
- Any view files in `client/src/views/` — no view changes
- Any composables — no composable changes

---

## Verification Checklist

- [ ] Sidebar visible and fixed on left at 220px width
- [ ] All 6 nav links visible vertically with icons
- [ ] Active route highlighted in blue
- [ ] Logo and subtitle visible in sidebar header
- [ ] LanguageSwitcher and ProfileMenu visible in sidebar footer
- [ ] FilterBar in white topbar above content, not in sidebar
- [ ] Content shifts right by 220px (no overlap with sidebar)
- [ ] All existing view content (tables, cards, charts) renders correctly
- [ ] Page does not have unexpected horizontal scroll
- [ ] Modals open and close correctly
