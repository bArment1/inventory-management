---
description: Redesign the Vue 3 app UI into a modern SaaS-style interface with a vertical navigation sidebar
---

Redesign this Vue 3 application's UI into a polished, modern SaaS-style interface. **Delegate ALL .vue file changes to the vue-expert subagent.**

## Goal

Transform the current layout from a top navigation bar to a **left vertical sidebar** with consistent spacing, typography, and a professional SaaS aesthetic throughout every view.

## Design System

### Layout
- **Sidebar**: Fixed left sidebar, 240px wide, full viewport height
  - App logo/name at the top
  - Navigation links stacked vertically with icons + labels
  - Active state: highlighted background (accent color), bold label
  - Bottom section: user profile / settings link
- **Main content area**: Takes remaining width (`margin-left: 240px`), scrollable
  - Top bar (optional): breadcrumb or page title + any global actions (filter bar, user avatar)
  - Content: padded container (`padding: 24px 32px`)

### Color Palette
- Background: `#0f172a` (sidebar), `#f8fafc` (main content area)
- Sidebar text: `#94a3b8` inactive, `#f1f5f9` active
- Sidebar active bg: `#1e293b`
- Accent: `#6366f1` (indigo) for active indicators and primary actions
- Card bg: `#ffffff`, border: `#e2e8f0`
- Text primary: `#0f172a`, secondary: `#64748b`

### Typography
- Font: system-ui or Inter (already loaded if available)
- Page titles: 20px, font-weight 600
- Section headers: 13px uppercase, letter-spacing 0.08em, `#64748b`
- Body: 14px, line-height 1.5

### Cards & Spacing
- Cards: white bg, `border-radius: 8px`, `box-shadow: 0 1px 3px rgba(0,0,0,0.08)`, `padding: 20px 24px`
- Section spacing: `gap: 20px` between cards
- Consistent 8px grid: use multiples of 8px for margins/padding

### Navigation Icons
Use simple SVG inline icons (no external library needed) for each nav item:
- Dashboard: grid/home icon
- Orders: list/document icon
- Inventory: box/cube icon
- Demand: chart/trend icon
- Spending: dollar/wallet icon
- Reports: bar-chart icon
- Backlog: clock/queue icon

## Steps

1. **Audit current structure**: Read `client/src/App.vue` to understand the current nav and layout structure.

2. **Redesign App.vue** (delegate to vue-expert):
   - Remove top nav bar
   - Add fixed left sidebar with logo, nav links (with icons), and profile section at bottom
   - Update main content wrapper: `margin-left: 240px`, `min-height: 100vh`, `background: #f8fafc`
   - Move `<FilterBar>` into the main content top area if currently in the nav
   - Keep `<router-view>` in the main content area

3. **Update global styles in App.vue** (delegate to vue-expert):
   - Reset default margins/padding
   - Apply font stack
   - Style scrollbar (optional, subtle)
   - Ensure sidebar is `position: fixed` and `z-index: 100`

4. **Polish each view** (delegate to vue-expert) — for each file in `client/src/views/*.vue`:
   - Wrap content in a consistent page container with `padding: 24px 32px`
   - Add a page header section: title (h1, 20px 600) + optional subtitle
   - Convert any plain `<div>` stat blocks into white cards with shadow
   - Ensure tables have `border-radius` on the wrapper, clean header row (`background: #f8fafc`)
   - Check spacing is on the 8px grid

5. **Update FilterBar component** (`client/src/components/FilterBar.vue`, delegate to vue-expert):
   - Style as a top bar within the main content area
   - Clean horizontal layout, small selects with consistent styling
   - Border-bottom separator from page content

6. **Verify the result**:
   - Start the app with `/start`
   - Use Playwright (`mcp__playwright__*`) to screenshot `http://localhost:3000`
   - Check: sidebar visible, active route highlighted, cards have consistent spacing, no layout overflow

## Constraints
- **Do not change any backend code or API endpoints**
- **Do not change routing logic** — only visual/layout changes
- **Do not remove any existing functionality** — only restyle
- Maintain all existing Vue component logic (props, emits, computed, watchers)
- Keep the filter system working exactly as before
- No emojis in the UI
