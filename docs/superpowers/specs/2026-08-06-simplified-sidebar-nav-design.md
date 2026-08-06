# Simplified Sidebar Navigation

Status: Approved (design) — ready for implementation planning
Date: 2026-08-06

## Problem

The left sidebar in the Paperclip UI (`ui/src/components/Sidebar.tsx`) currently exposes ~20
navigable items across ungrouped top items, a "Work" section, an "Agents" section (delegated to
`SidebarAgents.tsx`), and a "Company" section. This is too much surface area for the primary
workflow. The goal is to cut the always-visible sidebar down to a small, fixed set of
destinations.

## Goal

Reduce the sidebar to exactly this structure, as the new global default for every company and
every user (no new setting/flag — this replaces the current default outright):

```
[New Task]                         (button, unchanged)

WORK
  Inbox                            -> /inbox
  Tasks                            -> /issues

WORKFORCE                          (renamed from "Agents")
  Agents                           -> /agents/all
  Agents Tools                     -> /skills (existing Skills page, relabeled/repositioned)

COMPANY
  Org                              -> /org
  Setting                          -> /company/settings

──────────────
[Board account menu]               (unchanged — out of scope)
```

## What gets removed from the sidebar

These items are removed from the visible nav only. Their routes, pages, and functionality are
**not** deleted or disabled — they remain reachable by direct URL, they're just unlinked from the
sidebar:

- `Search` nav item (top, ungrouped) — Cmd/Ctrl+K remains the way to reach search
- `Dashboard` nav item (top, ungrouped) — the `/dashboard` page remains the landing page for a
  company (i.e. still loads first when you open a company), it just has no sidebar link once
  you've navigated away from it
- `Routines`, `Artifacts`, `Projects` (+ `SidebarStarredProjects`) from the "Work" section
- `Timeline`, `Costs`, `Activity` from the "Company" section
- The entire pinned/starred-agents + live-run display currently rendered by
  `<SidebarAgents streamlined={streamlined} />` — replaced by a single static "Agents" link (see
  below)

Items already hidden behind existing experimental flags and currently OFF in this environment
(`Cases`, `Pipelines`, `Goals`, `Apps`, `Workspaces`, `Decisions`, `Status`, `Conference Room`)
need no changes — they're already absent from the default view and stay that way.

## Implementation approach

**Single-file change, no new flags, no backend changes.** Edit
`ui/src/components/Sidebar.tsx` only:

1. Delete the JSX for every removed item listed above (`Search`, `Dashboard` nav item, `Routines`,
   `Artifacts`, the `streamlined ? <Projects/StarredProjects> : null` block, `Timeline`, `Costs`,
   `Activity`).
2. Note on current structure: unlike "Work" and "Company", the existing `<SidebarAgents
   streamlined={streamlined} />` call is **not** wrapped in a `<SidebarSection>` in
   `Sidebar.tsx` today — its "Agents" header and its own collapsible behavior are rendered
   internally by `SidebarAgents.tsx`. Since that component is being bypassed entirely (next
   step), this design needs a **new** `<SidebarSection label="Workforce" ...>` wrapper added in
   `Sidebar.tsx`, with its own new collapsible state (e.g. `const [workforceOpen,
   setWorkforceOpen] = useState(true)`, following the exact same pattern as the existing
   `workOpen`/`companyOpen` state).
3. Replace the `<SidebarAgents streamlined={streamlined} />` call with the new `<SidebarSection
   label="Workforce">` from step 2, containing two static `<SidebarNavItem>` entries:
   - `Agents` → `to="/agents/all"` (reuse the `Users` icon — this is the same icon and route
     `SidebarAgents.tsx` itself already uses for its own "Browse agents" link, so it stays
     visually consistent)
   - `Agents Tools` → `to="/skills"` (reuse the existing `Boxes` icon currently used for the
     "Skills" item being removed from the Work section)
4. Keep the existing `<SidebarSection label="Company" ...>` wrapper as-is (label unchanged) around
   just `Org` and the new `Setting` item (`to="/company/settings"`, `Settings` icon — this route
   and nav item already exist in code, see verification note below).
5. Remove now-unused imports this leaves behind (e.g. `LayoutDashboard`, `Search` icon,
   `Repeat`, `Package` if no longer referenced, `FolderOpen`, `GanttChartSquare`, `DollarSign`,
   `History`, `SidebarProjects`, `SidebarStarredProjects`, `SidebarAgents` import) and the
   now-dead `workOpen`/`companyOpen` collapsible state only if those sections are removed
   entirely (they are not — Work and Company/Workforce sections remain, just trimmed, so their
   collapsible state stays).

**Explicitly not changed:** `SidebarAgents.tsx` (675 lines of starred/live-run logic) is left
untouched — the trimmed nav simply stops calling it. No new experimental-settings flag is added;
this is a direct default-behavior change, consistent with how this exact file already describes
prior UI simplifications ("Streamlined left navigation ... is now the standard product sidebar
(PAP-12472). The former experimental opt-out was retired") — i.e. this codebase's own convention
is to bake simplifications in as the new default rather than gate them.

## Pre-existing discrepancy to verify during implementation

During the design walkthrough, the running dev server showed the "Company" section containing
only `Org` and `Timeline` — but the current code (`Sidebar.tsx` as of this design) renders `Org`,
`Timeline`, `Costs`, `Activity`, and `Settings` unconditionally (no experimental flag gates any of
the last three). This is most likely a stale dev-server bundle rather than a real gating
mechanism, but **implementation should confirm** (e.g. after a clean `pnpm dev` restart) that
`Setting` actually renders once these changes land, rather than assuming the existing
`/company/settings` nav item "just works." If it turns out there is a real (currently
undiscovered) gate hiding `Settings`/`Costs`/`Activity`, that gate needs to be found and accounted
for before this design's `Setting` item can be considered done.

## Out of scope

- The "Agents Tools" page itself is **not** being redesigned here — it's a straight relabel/reuse
  of the existing Skills page at `/skills`. Merging Skills with MCP tooling into a genuinely new
  "Agents Tools" page is a separate, future design.
- No changes to `SidebarAgents.tsx`, the resource-memberships starring feature, or any backend/API
  code.
- No new user- or company-level setting to toggle between "classic" and "simplified" nav — this
  replaces the default for everyone.
- The unrelated uncommitted local fix in `ui/src/main.tsx` (gating service-worker registration to
  production builds) and the unrelated uncommitted deletions under `.claude/agents/` and
  `.claude/skills/` observed in `git status` during this session are pre-existing local working-tree
  state, not part of this change.

## Testing / verification

- Manual: load the app, confirm the sidebar shows exactly the structure above for a freshly
  loaded company, in both collapsed (rail) and expanded states.
- Manual: confirm `/dashboard`, `/routines`, `/artifacts`, `/projects`, `/timeline`, `/costs`,
  `/activity`, `/search` still load correctly by direct URL even though unlinked.
- Manual: confirm `/agents/all` and `/skills` still load correctly from the new "Agents" /
  "Agents Tools" links.
- Confirm `/company/settings` renders (resolving the discrepancy noted above).
- Run `pnpm -r typecheck` (unused-import removal is the main typecheck risk here) and
  `pnpm check:token-gates` per this repo's UI change conventions.
- No automated test coverage is expected to exist for exact sidebar item counts; if any existing
  test asserts on the presence of removed items (e.g. a Playwright test clicking "Routines" from
  the sidebar), it needs to be updated to navigate by URL instead, or removed if it becomes
  redundant. Search `ui/` test suites for references to the removed nav items during
  implementation.
