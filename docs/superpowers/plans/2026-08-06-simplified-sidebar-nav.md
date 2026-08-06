# Simplified Sidebar Navigation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Trim the app's left sidebar (`ui/src/components/Sidebar.tsx`) down to a fixed, global-default set of items — New Task, Work (Inbox, Tasks), Workforce (Agents, Agents Tools), Company (Org, Settings) — removing Search, Dashboard, Routines, Artifacts, Projects, Timeline, Costs, and Activity from the visible nav without deleting their routes/pages.

**Architecture:** Single-file, hardcoded-JSX edit (no new flags, no config layer, no backend changes) — this file already renders nav items as literal JSX with per-item boolean gates for optional/experimental items, and this change follows that exact pattern rather than introducing new abstraction. `SidebarAgents.tsx` (the component that currently renders pinned/starred/live agents) is bypassed entirely in favor of two static links; the component itself is left untouched since other things may still reference it later.

**Tech Stack:** React 18, TypeScript, Vitest + `react-dom/client` (no React Testing Library in this file's existing tests — they query the DOM directly), lucide-react icons.

## Global Constraints

- Single file changes only: `ui/src/components/Sidebar.tsx` (implementation) and `ui/src/components/Sidebar.test.tsx` (tests). No other file is modified.
- No new experimental-settings flag, no new DB/API surface, no new user- or company-level preference. This replaces the default for every company and every user.
- Routes/pages for removed nav items are NOT deleted or disabled — only their sidebar links are removed. Do not touch `App.tsx` routes or the target pages (`Dashboard.tsx`, `Routines.tsx`, etc.).
- Do not modify `SidebarAgents.tsx`, `SidebarProjects.tsx`, or `SidebarStarredProjects.tsx` — stop importing/calling them from `Sidebar.tsx`, but leave their own files untouched.
- The live-runs shared-polling block (`useSharedPollingQuery`/`usePublishSharedQueryData` with `resourceKey: "live-runs"`) in `Sidebar.tsx` must be **kept** even though its only current consumer (`liveRunCount` on the Dashboard nav item) is being removed — this file is the always-mounted "leader" (`leaderOnly: true`) for a shared query cache that `SidebarAgents.tsx`, `Routines.tsx`, `Issues.tsx`, `Inbox.tsx`, `IssueDetail.tsx`, `ProjectDetail.tsx`, `ExecutionWorkspaceDetail.tsx`, and `Agents.tsx` all read from via the same `resourceKey: "live-runs"`. Only the now-dead final derived line (`const liveRunCount = liveRuns?.length ?? 0;`) is removed; everything that produces and publishes `liveRuns` stays.
- Nav item label is "Settings" (plural, matching the existing page title elsewhere in the app), not "Setting".
- Design spec: `docs/superpowers/specs/2026-08-06-simplified-sidebar-nav-design.md`.

---

## Task 1: Simplify Sidebar.tsx to the trimmed navigation, with tests updated first

**Files:**
- Modify: `ui/src/components/Sidebar.tsx` (full rewrite of imports, hook usage, and returned JSX — see below)
- Modify: `ui/src/components/Sidebar.test.tsx:101-113` (remove now-pointless mocks), `:162-177`, `:204-269`, `:271-291`, `:339-362`, `:408-424`, `:575-598` (see exact edits below)

**Interfaces:**
- Consumes: existing `SidebarSection` (`ui/src/components/SidebarSection.tsx`, unchanged — props `label: string`, `children: ReactNode`, `collapsible?: { open: boolean; onOpenChange: (open: boolean) => void }`), `SidebarNavItem` (`ui/src/components/SidebarNavItem.tsx`, unchanged — relevant props `to: string`, `label: string`, `icon?: LucideIcon`, plus optional `badge`/`badgeLabel`/`badgeTone`/`alert`/`textBadge`).
- Produces: no new exports. `Sidebar` (default named export, unchanged signature `export function Sidebar()`) is consumed by `ui/src/components/Layout.tsx`, which is not modified.

### Step 1: Update the test mocks that reference components `Sidebar.tsx` will no longer import

`SidebarAgents`, `SidebarProjects`, and `SidebarStarredProjects` will no longer be imported by `Sidebar.tsx` after this task, so their mocks in the test file become dead. In `ui/src/components/Sidebar.test.tsx`, delete these three `vi.mock` blocks:

```tsx
vi.mock("./SidebarAgents", () => ({
  SidebarAgents: ({ streamlined }: { streamlined?: boolean }) => (
    <div data-testid="sidebar-agents" data-streamlined={String(streamlined)} />
  ),
}));

vi.mock("./SidebarProjects", () => ({
  SidebarProjects: () => <div data-testid="sidebar-projects">Projects collapsible</div>,
}));

vi.mock("./SidebarStarredProjects", () => ({
  SidebarStarredProjects: () => <div data-testid="sidebar-starred-projects" />,
}));
```

(These sit right after the `vi.mock("./SidebarCompanyMenu", ...)` block, roughly lines 97–113.)

### Step 2: Remove the six obsolete test cases

Delete these `it(...)` blocks from `ui/src/components/Sidebar.test.tsx` in full — each asserts on an item/behavior this task removes:

1. `it("shows Search as a nav item instead of a header icon", ...)` (original lines 162–177) — Search nav item is being removed entirely.
2. `it("streamlined (flag ON): keeps Task wording, top-level Projects link, no per-project collapsible", ...)` (original lines 204–229) — asserts a `/projects` link and `sidebar-agents` testid, both gone.
3. `it("defaults to streamlined navigation while experimental settings are loading", ...)` (original lines 231–245) — same obsolete assertions.
4. `it("streamlined is now standard: a stale enableStreamlinedLeftNavigation=false opt-out is ignored", ...)` (original lines 247–269) — same; there is no more classic/streamlined branch to test.
5. `it("shows Skills directly below Artifacts in Work", ...)` (original lines 339–362) — both Artifacts and this exact Skills placement are gone.
6. `it("places Timeline in the Company section", ...)` (original lines 408–424) — Timeline is removed from the sidebar entirely.

### Step 3: Fix the two tests whose assertions rely on facts that change but whose core intent survives

In `it("renders plugin sidebar slots in Work below Workspaces", ...)`, replace:

```tsx
    const primaryNavText = container.querySelector("nav > div:first-child")?.textContent ?? "";
    expect(primaryNavText).toContain("Inbox");
    expect(primaryNavText).not.toContain("Plugin slot outlet");
```

with:

```tsx
    // Inbox now lives inside the Work section (not the top ungrouped block).
    expect(primaryNavText).not.toContain("Inbox");
    expect(workText).toContain("Inbox");
```

(`workText` is already computed a few lines above this block in the same test — reuse it; don't redeclare.) Keep `primaryNavText` declared as before (it's still needed for the `not.toContain("Plugin slot outlet")` assertion) — just add the new line, don't remove the existing `primaryNavText` declaration.

In `it("keeps the collapsed rail top bar to just the company logo (no clipped toggle)", ...)`, replace:

```tsx
    // Search survives the rail as an icon-only nav item — the old
    // header icon was dropped entirely here, leaving the rail with no visible
    // search affordance.
    const railSearchLink = [...container.querySelectorAll("nav a")]
      .find((anchor) => anchor.getAttribute("href") === "/search");
    expect(railSearchLink).toBeTruthy();
```

with:

```tsx
    // Inbox survives the rail as an icon-only nav item.
    const railInboxLink = [...container.querySelectorAll("nav a")]
      .find((anchor) => anchor.getAttribute("href") === "/inbox");
    expect(railInboxLink).toBeTruthy();
```

### Step 4: Add new tests asserting the trimmed structure

Add these `it(...)` blocks to the `describe("Sidebar", ...)` block (anywhere after the existing tests is fine, e.g. at the end just before the closing `});`):

```tsx
  it("renders the trimmed default navigation structure", async () => {
    mockInstanceSettingsApi.getExperimental.mockResolvedValue({});
    const root = await renderSidebar();

    const navLinks = [...container.querySelectorAll("nav a")];
    const linkHref = (label: string) =>
      navLinks.find((a) => a.textContent?.trim() === label)?.getAttribute("href");

    expect(container.textContent).toContain("New Task");
    expect(linkHref("Inbox")).toBe("/inbox");
    expect(linkHref("Tasks")).toBe("/issues");
    expect(linkHref("Agents")).toBe("/agents/all");
    expect(linkHref("Agents Tools")).toBe("/skills");
    expect(linkHref("Org")).toBe("/org");
    expect(linkHref("Settings")).toBe("/company/settings");

    const sections = [...container.querySelectorAll("nav > div")];
    const workSection = sections.find((section) => section.textContent?.startsWith("Work"));
    const workforceSection = sections.find((section) => section.textContent?.startsWith("Workforce"));
    const companySection = sections.find((section) => section.textContent?.startsWith("Company"));
    expect(workSection?.textContent).toContain("Inbox");
    expect(workSection?.textContent).toContain("Tasks");
    expect(workforceSection?.textContent).toContain("Agents");
    expect(workforceSection?.textContent).toContain("Agents Tools");
    expect(companySection?.textContent).toContain("Org");
    expect(companySection?.textContent).toContain("Settings");

    flushSync(() => {
      root.unmount();
    });
  });

  it("does not render Search, Dashboard, Routines, Artifacts, Projects, Timeline, Costs, or Activity", async () => {
    mockInstanceSettingsApi.getExperimental.mockResolvedValue({});
    const root = await renderSidebar();

    const navLabels = [...container.querySelectorAll("nav a")].map((a) => a.textContent?.trim());
    for (const removed of ["Search", "Dashboard", "Routines", "Artifacts", "Projects", "Timeline", "Costs", "Activity"]) {
      expect(navLabels).not.toContain(removed);
    }

    flushSync(() => {
      root.unmount();
    });
  });

  it("does not render the SidebarAgents component", async () => {
    mockInstanceSettingsApi.getExperimental.mockResolvedValue({});
    const root = await renderSidebar();

    expect(container.querySelector('[data-testid="sidebar-agents"]')).toBeNull();
    expect(container.querySelector('[data-testid="sidebar-projects"]')).toBeNull();
    expect(container.querySelector('[data-testid="sidebar-starred-projects"]')).toBeNull();

    flushSync(() => {
      root.unmount();
    });
  });
```

### Step 5: Run the test file and confirm the new/modified tests fail

Run: `cd ui && npx vitest run src/components/Sidebar.test.tsx`

Expected: the three new tests from Step 4 FAIL (current `Sidebar.tsx` still renders Search/Dashboard/Routines/Artifacts/Projects/Timeline/Costs/Activity, has no "Workforce" section, and still renders `SidebarAgents`). The two fixed tests from Step 3 should also FAIL at this point (current code still has Search in the rail, and Inbox is still in the top ungrouped block, not Work). This confirms the tests actually exercise the change about to be made.

### Step 6: Rewrite `ui/src/components/Sidebar.tsx`

Replace the entire file content with:

```tsx
import {
  Inbox,
  ListChecks,
  CircleDot,
  Target,
  Network,
  Boxes,
  Layers,
  GitBranch,
  Settings,
  PanelLeftClose,
  PanelLeftOpen,
  Pin,
  AppWindow,
  MessagesSquare,
  LayoutGrid,
  SquarePen,
  Users,
} from "lucide-react";
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { SidebarSection } from "./SidebarSection";
import { SidebarNavItem } from "./SidebarNavItem";
import { useDialogActions } from "../context/DialogContext";
import { useCompany } from "../context/CompanyContext";
import { useSidebar } from "../context/SidebarContext";
import { attentionApi } from "../api/attention";
import { heartbeatsApi } from "../api/heartbeats";
import { instanceSettingsApi } from "../api/instanceSettings";
import { queryKeys } from "../lib/queryKeys";
import { attentionBadgeCount } from "../lib/attention";
import { useInboxBadge } from "../hooks/useInboxBadge";
import { usePublishSharedQueryData, useSharedPollingQuery } from "../hooks/useSharedPolling";
import { Button } from "@/components/ui/button";
import { Tooltip, TooltipContent, TooltipTrigger } from "@/components/ui/tooltip";
import { cn, SIDEBAR_RAIL_HIDDEN_LABEL } from "../lib/utils";
import { PluginSlotOutlet } from "@/plugins/slots";
import { PluginLauncherOutlet } from "@/plugins/launchers";
import { SidebarCompanyMenu } from "./SidebarCompanyMenu";

export function Sidebar() {
  const { openNewIssue } = useDialogActions();
  // Every labeled section is collapsible (session-scoped, default open) —
  // one policy across static nav groups and the data-driven sections.
  const [workOpen, setWorkOpen] = useState(true);
  const [workforceOpen, setWorkforceOpen] = useState(true);
  const [companyOpen, setCompanyOpen] = useState(true);
  const { selectedCompanyId, selectedCompany } = useCompany();
  const { isMobile, collapsed, collapseLocked, peeking, toggleCollapsed, setCollapsed } = useSidebar();
  const rail = collapsed && !peeking;
  const inboxBadge = useInboxBadge(selectedCompanyId);
  const { data: experimentalSettings } = useQuery({
    queryKey: queryKeys.instance.experimentalSettings,
    queryFn: () => instanceSettingsApi.getExperimental(),
  });
  // Nothing in this file renders a live-run count anymore (the Dashboard nav
  // item, the only consumer, is gone), but this poll+publish must stay: this
  // component is always mounted, so it is the shared "live-runs" leader
  // (leaderOnly: true) that SidebarAgents, Routines, Issues, Inbox,
  // IssueDetail, ProjectDetail, ExecutionWorkspaceDetail, and the Agents page
  // all read from via the same `resourceKey: "live-runs"` shared-polling
  // query. Removing it would silently change their polling behavior.
  const liveRunsQueryKey = queryKeys.liveRuns(selectedCompanyId!);
  const sharedLiveRuns = useSharedPollingQuery({
    companyId: selectedCompanyId,
    resourceKey: "live-runs",
    queryKey: liveRunsQueryKey,
    enabled: !!selectedCompanyId,
    // Event-sourced via LiveUpdatesProvider (GitHub issue 9627) + reconnect reconcile — no
    // interval poll needed. Polling here also re-armed React Query's timer on
    // every live-event cache write, a major source of steady-state churn.
    refetchInterval: false,
    leaderOnly: true,
  });
  const { data: liveRuns, dataUpdatedAt: liveRunsUpdatedAt } = useQuery({
    queryKey: liveRunsQueryKey,
    queryFn: () => heartbeatsApi.liveRunsForCompany(selectedCompanyId!),
    enabled: sharedLiveRuns.enabled,
    refetchInterval: sharedLiveRuns.refetchInterval,
  });
  usePublishSharedQueryData(sharedLiveRuns, liveRuns, liveRunsUpdatedAt);
  const showWorkspacesLink = experimentalSettings?.enableIsolatedWorkspaces === true;
  const showApps = experimentalSettings?.enableApps === true;
  const showPipelines = experimentalSettings?.enablePipelines === true;
  const showStatusCards = experimentalSettings?.enableStatusCards === true;
  const goalsLinkPending = experimentalSettings === undefined;
  const showGoalsLink = experimentalSettings?.enableGoalsSidebarLink === true;
  // Decisions (attention home) is an experimental surface (PAP-13481): the nav
  // item is hidden entirely until the flag is enabled (same no-flash pattern as
  // showWorkspacesLink — it defaults hidden, so no placeholder is needed).
  const showDecisions = experimentalSettings?.enableDecisions === true;
  const { data: attentionFeed } = useQuery({
    queryKey: queryKeys.attention(selectedCompanyId!),
    queryFn: () => attentionApi.list(selectedCompanyId!),
    enabled: !!selectedCompanyId && showDecisions,
    refetchInterval: 60_000,
  });
  const attentionCount = attentionBadgeCount(attentionFeed);
  const showCases = experimentalSettings?.enableCases === true;
  // Conference Room Chat flag (PAP-136/PAP-137): the Conference Room nav item
  // is a new surface, hidden entirely while the flag is off (same no-flash
  // pattern as showWorkspacesLink above).
  const conferenceRoomChatEnabled = experimentalSettings?.enableConferenceRoomChat === true;

  const pluginContext = {
    companyId: selectedCompanyId,
    companyPrefix: selectedCompany?.issuePrefix ?? null,
  };

  return (
    <aside className="w-full h-full min-h-0 border-r border-border bg-background flex flex-col">
      {/* Top bar: Company name (bold) + collapse control — aligned with top
          sections (no visible border). */}
      <div className="flex items-center gap-1 px-3 h-12 shrink-0">
        <SidebarCompanyMenu />
        {/* In the collapsed rail the toggle doesn't fit beside the logo —
            keeping it would overflow the 64px rail and squeeze the logo out of
            alignment with the icon column below it. It returns as
            soon as the panel is expanded (pinned) or peeking. Expansion in the
            rail is still reachable via hover-peek + Pin and Cmd/Ctrl+B. */}
        {!rail ? (
          <>
            {/* Desktop-only collapse/expand affordance. While peeking (hover flyout
                over the collapsed rail) it becomes a Pin that promotes the peek to a
                pinned-expanded sidebar; otherwise it toggles the pinned rail. Mobile
                uses the off-canvas drawer, so this control is hidden there. It is
                also hidden while a secondary sidebar forces the rail (collapseLocked):
                the user cannot expand the primary while a secondary sidebar is shown. */}
            {!isMobile && !collapseLocked ? (
              peeking ? (
                <Button
                  variant="ghost"
                  size="icon-sm"
                  className="text-muted-foreground shrink-0"
                  aria-label="Keep sidebar expanded"
                  title="Keep sidebar expanded"
                  onClick={() => setCollapsed(false)}
                >
                  <Pin className="h-4 w-4" />
                </Button>
              ) : (
                <Button
                  variant="ghost"
                  size="icon-sm"
                  className="text-muted-foreground shrink-0"
                  aria-expanded={!collapsed}
                  aria-label={collapsed ? "Expand sidebar" : "Collapse sidebar"}
                  title={collapsed ? "Expand sidebar" : "Collapse sidebar"}
                  onClick={() => toggleCollapsed()}
                >
                  {collapsed ? <PanelLeftOpen className="h-4 w-4" /> : <PanelLeftClose className="h-4 w-4" />}
                </Button>
              )
            ) : null}
          </>
        ) : null}
      </div>

      <nav className="flex-1 min-h-0 overflow-y-auto scrollbar-auto-hide flex flex-col gap-4 pointer-coarse:gap-3 px-3 py-2">
        <div className="flex flex-col gap-0.5">
          {/* New Task button aligned with nav items */}
          {(() => {
            const newTaskButton = (
              <button
                onClick={() => openNewIssue()}
                data-slot="icon-button"
                aria-label={rail ? "New Task" : undefined}
                className="flex items-center gap-2.5 mx-2 rounded-lg px-2 py-1.5 pointer-coarse:py-1 text-(length:--text-compact) font-medium text-foreground/80 hover:bg-accent/50 hover:text-foreground transition-colors"
              >
                <SquarePen className="h-4 w-4 shrink-0" />
                <span className={rail ? SIDEBAR_RAIL_HIDDEN_LABEL : "truncate"}>New Task</span>
              </button>
            );
            return rail ? (
              <Tooltip>
                <TooltipTrigger asChild>{newTaskButton}</TooltipTrigger>
                <TooltipContent side="right">New Task</TooltipContent>
              </Tooltip>
            ) : (
              newTaskButton
            );
          })()}
          {showDecisions ? (
            <SidebarNavItem
              to="/decisions"
              label="Decisions"
              icon={ListChecks}
              badge={attentionCount}
              badgeLabel="decisions"
            />
          ) : null}
          {showStatusCards ? (
            <SidebarNavItem to="/status" label="Status" icon={LayoutGrid} textBadge="beta" />
          ) : null}
          {conferenceRoomChatEnabled ? (
            <SidebarNavItem to="/board-chat" label="Conference Room" icon={MessagesSquare} />
          ) : null}
        </div>

        <SidebarSection label="Work" collapsible={{ open: workOpen, onOpenChange: setWorkOpen }}>
          <SidebarNavItem
            to="/inbox"
            label="Inbox"
            icon={Inbox}
            badge={inboxBadge.inbox}
            badgeLabel="unread"
            badgeTone={inboxBadge.failedRuns > 0 ? "danger" : "default"}
            alert={inboxBadge.failedRuns > 0}
          />
          <SidebarNavItem to="/issues" label="Tasks" icon={CircleDot} />
          {showCases ? (
            <SidebarNavItem to="/cases" label="Cases" icon={Layers} textBadge="beta" />
          ) : null}
          {showPipelines ? (
            <SidebarNavItem to="/pipelines" label="Pipelines" icon={GitBranch} />
          ) : null}
          {showGoalsLink ? (
            <SidebarNavItem to="/goals" label="Goals" icon={Target} />
          ) : goalsLinkPending ? (
            <div
              data-testid="sidebar-goals-placeholder"
              className="h-8 pointer-coarse:h-7"
              aria-hidden="true"
            />
          ) : null}
          {showWorkspacesLink ? (
            <SidebarNavItem to="/workspaces" label="Workspaces" icon={GitBranch} />
          ) : null}
          <PluginSlotOutlet
            slotTypes={["sidebar"]}
            context={pluginContext}
            className="flex flex-col gap-0.5"
            itemClassName="text-(length:--text-compact) font-medium"
            missingBehavior="placeholder"
          />
          <PluginLauncherOutlet
            placementZones={["sidebar"]}
            context={pluginContext}
            className="flex flex-col gap-0.5"
            itemClassName="text-(length:--text-compact) font-medium"
          />
        </SidebarSection>

        <SidebarSection label="Workforce" collapsible={{ open: workforceOpen, onOpenChange: setWorkforceOpen }}>
          <SidebarNavItem to="/agents/all" label="Agents" icon={Users} />
          <SidebarNavItem to="/skills" label="Agents Tools" icon={Boxes} />
        </SidebarSection>

        <SidebarSection label="Company" collapsible={{ open: companyOpen, onOpenChange: setCompanyOpen }}>
          <SidebarNavItem to="/org" label="Org" icon={Network} />
          {showApps ? <SidebarNavItem to="/apps" label="Apps" icon={AppWindow} /> : null}
          <SidebarNavItem to="/company/settings" label="Settings" icon={Settings} />
        </SidebarSection>

        <PluginSlotOutlet
          slotTypes={["sidebarPanel"]}
          context={pluginContext}
          className="flex flex-col gap-3"
          itemClassName="rounded-lg border border-border p-3"
          missingBehavior="placeholder"
        />
      </nav>
    </aside>
  );
}
```

Notes on what changed relative to the original, for review purposes:
- Removed imports: `LayoutDashboard`, `DollarSign`, `History`, `Search`, `Repeat`, `Package`, `FolderOpen`, `GanttChartSquare`, `SidebarAgents`, `SidebarProjects`, `SidebarStarredProjects`. Added import: `Users`.
- Removed the `Search` and `Dashboard` `SidebarNavItem`s from the top ungrouped block.
- Moved the `Inbox` `SidebarNavItem` from the top ungrouped block into the `Work` section (now its first child).
- Removed `Routines`, `Artifacts`, `Skills` (as a Work-section item — it reappears below as "Agents Tools"), and the `streamlined ? <Projects + StarredProjects> : null` block from `Work`.
- Removed the `streamlined` constant entirely (it had exactly three consumers, all now deleted: the Projects/StarredProjects block, the classic `SidebarProjects` fallback branch, and the `<SidebarAgents streamlined={streamlined} />` call).
- Added a new `Workforce` `SidebarSection` (with its own new `workforceOpen`/`setWorkforceOpen` state) replacing the old bare `<SidebarAgents streamlined={streamlined} />` call, containing two static links: Agents → `/agents/all`, Agents Tools → `/skills`.
- Removed `Timeline`, `Costs`, `Activity` from the `Company` section; kept `Org`, the flag-gated `Apps`, and `Settings` (relabeled from the same `/company/settings` route/icon that already existed).
- Removed the now-dead `const liveRunCount = liveRuns?.length ?? 0;` line and the `liveCount={liveRunCount}` prop (its only use). Kept the rest of the live-runs polling block per the Global Constraints note above.

### Step 7: Run the test file and confirm all tests pass

Run: `cd ui && npx vitest run src/components/Sidebar.test.tsx`

Expected: PASS, all tests including the three new ones from Step 4.

### Step 8: Typecheck

Run: `pnpm -r typecheck`

Expected: no errors. This is the main safety net for unused-import mistakes (e.g. if any of the removed icon imports were still referenced somewhere the diff above missed).

### Step 9: Manual verification against the running dev server

1. Start (or reuse) the dev server: `pnpm dev`.
2. Open a company's dashboard in the browser and confirm the sidebar shows exactly: New Task, Work (Inbox, Tasks), Workforce (Agents, Agents Tools), Company (Org, Settings) — plus the Board account menu at the bottom, unchanged. Check both the expanded sidebar and the collapsed rail (toggle via the collapse button).
3. **Resolve the pre-existing discrepancy noted in the design spec:** confirm the `Settings` link actually renders and navigates to `/company/settings` correctly. If it's missing or broken, that's a pre-existing issue independent of this change (the design spec's code review found `Settings` was already unconditional in source) — investigate and note findings before considering this task done, since this design's `Settings` item depends on that route already working.
4. Confirm removed-from-nav routes are still directly reachable by URL: `/dashboard`, `/routines`, `/artifacts`, `/projects`, `/timeline`, `/costs`, `/activity`, `/search`.
5. Confirm `/agents/all` and `/skills` load correctly from the new Agents / Agents Tools links.

### Step 10: Check for stray references in other test suites

Run: `grep -rn '"Routines"\|"Artifacts"\|"Timeline"\|to="/search"\|label="Search"\|label="Dashboard"' ui/src --include="*.test.tsx" --include="*.test.ts"`

This confirms `Sidebar.test.tsx` is the only test file that asserted on these sidebar-specific labels (already verified during planning — `Layout.test.tsx`'s only related reference is to the unrelated `/skills/studio` rail-forcing route, not a sidebar label). If this turns up any other affected test, stop and evaluate it before proceeding — don't blindly edit unrelated files.

### Step 11: Commit

```bash
git add ui/src/components/Sidebar.tsx ui/src/components/Sidebar.test.tsx
git commit -m "$(cat <<'EOF'
feat(ui): simplify the sidebar to a fixed core nav set

Trim the left sidebar to New Task, Work (Inbox, Tasks), Workforce
(Agents, Agents Tools), and Company (Org, Settings) as the new global
default. Removed items (Search, Dashboard, Routines, Artifacts,
Projects, Timeline, Costs, Activity) keep their routes/pages — only
the sidebar links are gone. SidebarAgents' starred/live-run pinning is
replaced by two static links; the live-runs shared-polling leader in
this file is kept since other pages still read from it.

See docs/superpowers/specs/2026-08-06-simplified-sidebar-nav-design.md

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
EOF
)"
```

---

## Self-Review Notes

- **Spec coverage:** every item in the design spec's "Goal" structure (New Task, Work/Inbox/Tasks, Workforce/Agents/Agents Tools, Company/Org/Settings) and every item in "What gets removed" (Search, Dashboard, Routines, Artifacts, Projects+StarredProjects, Timeline, Costs, Activity, SidebarAgents pinning) is covered by Step 6's rewritten file and verified by Steps 4/7. The spec's "Pre-existing discrepancy to verify" is covered by Step 9.3. The spec's out-of-scope items (SidebarAgents.tsx internals, resource-memberships starring, new flags) are explicitly untouched per the Global Constraints.
- **Placeholder scan:** no TBD/TODO; every step has literal code, not descriptions of code.
- **Type consistency:** `SidebarNavItem`'s `icon` prop type (`LucideIcon`) matches how `Users`/`Boxes`/etc. are passed throughout; `SidebarSection`'s `collapsible` prop shape (`{ open, onOpenChange }`) matches the new `workforceOpen`/`setWorkforceOpen` pair, consistent with the existing `workOpen`/`companyOpen` usage.
