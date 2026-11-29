# Hush Browser - 23 Google Stitch Prompts (copy-paste ready)

Each prompt below is **fully self-contained**: the design system is already included, so just copy the content of one code block and paste it into Google Stitch (Desktop mode).

**Suggested order:** 1 -> 2 -> 3 -> 19 -> 23 first (locks in the look), then the rest.

**Consistency tip:** after Frame 1 is generated, use it as the reference/edit base for the later frames.

## Index

1. Main browser window (default state)
2. Collapsed sidebar (icon rail)
3. Sidebar peek (hover-reveal overlay)
4. New tab page
5. Address bar focused with suggestions
6. Workspace switcher popover
7. Create workspace modal
8. Tab context menu and hover states
9. Tab groups and drag-and-drop
10. Split-screen browsing (2 panes)
11. Split-screen 2x2 grid variant
12. Bookmarks panel
13. History panel
14. Downloads popover
15. Site info and permissions popover
16. Command palette
17. Keyboard shortcuts reference
18. Settings page (Appearance)
19. Light theme main window
20. Responsive narrow window
21. Empty states
22. Tab hover preview and tab states
23. Design system and component sheet

---

## Prompt 1: Main browser window (default state)

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 1 - Main browser window, sidebar expanded, dark theme.

Left sidebar (264px), top to bottom:
1. Workspace selector row: small rounded-square workspace icon (sage tint) + "Personal" label + chevron-down, with a "collapse sidebar" icon button on the right.
2. Compact navigation row: back, forward, reload icon buttons.
3. "Pinned" section: a 3x2 grid of rounded 40px pinned tab tiles with simple generic monochrome glyph favicons (mail, code brackets, notes, pen, calendar, music note) in muted tones. One tile is active with a subtle lighter surface and a thin sage left indicator.
4. Thin divider, then the regular vertical tabs list (36px rows, favicon + truncated title + hover-only close "x"): "Design notes", "Project board", "Inbox (3)", "Style guide", "Ambient mix". The active tab has surface #303034, a sage 2px left bar and primary text.
5. A collapsible tab group named "Research" with a small muted sage dot, containing 3 indented tabs.
6. "+ New Tab" row with a Cmd+T shortcut chip.
7. Bottom bar pinned to the sidebar bottom: icon buttons for Bookmarks, History, Downloads, Settings, plus a small workspace dot-switcher (3 dots).

Top toolbar (40px, aligned over the content area): centered pill-shaped address bar (radius 10px, surface #222225) with a lock icon, URL "example.com/notes/overview", and a star (bookmark) icon at the right. Far right: split-view icon, extensions puzzle icon, and a profile avatar circle.

Main content: a generic placeholder web page (simple article layout: one heading, two short paragraphs, one soft grey image block, plain and uncluttered, clearly NOT styled like any real website or brand) shown inside the rounded viewport card. Chrome is visually quiet, content dominates.
```

---

## Prompt 2: Collapsed sidebar (icon rail)

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 2 - Same browser window with the sidebar COLLAPSED to a 56px icon rail.

Rail contents, top to bottom: workspace icon, a divider, 6 pinned favicons as 32px rounded tiles (active one highlighted with a soft surface and sage dot), divider, 5 regular tab favicons stacked (active one highlighted), a "+" new tab button, then at the bottom: bookmarks, history, downloads, settings icons, and an "expand sidebar" icon.

Show a tooltip on one hovered favicon: "Project board" in a small rounded elevated tooltip with the URL "example.com/board" in secondary text.

The web content viewport expands to fill the freed space. Toolbar stays compact with the address bar centered. Show the sidebar toggle icon in the toolbar with a keyboard hint tooltip "Cmd+B".
```

---

## Prompt 3: Sidebar peek (hover-reveal overlay)

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 3 - Sidebar in "peek" mode. The sidebar is collapsed, but the user moved the cursor to the left screen edge, so the full 264px sidebar slides over the content as a floating rounded panel (14px radius, 8px margin from window edges, soft shadow, slightly translucent charcoal with subtle backdrop blur).

Show the same sidebar content as the expanded state (workspace selector, pinned grid, tabs, "Research" group, bottom actions). The web content underneath is slightly dimmed (4% black overlay). Show a small "Pin sidebar" icon button at the top-right of the floating panel. Show a hover state on one tab row.
```

---

## Prompt 4: New tab page

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 4 - New Tab page, sidebar expanded, active tab titled "New Tab".

The viewport shows an elegant, calm, centered layout on charcoal #141415:
- A small original Hush wordmark glyph (simple abstract circle-and-line mark) above a large centered search field (560px wide, 48px tall, radius 14px, surface #222225) with a search icon, placeholder "Search or enter address", and a "Cmd+L" chip on the right.
- Below: a row of 8 "Quick access" site tiles (64px rounded squares with favicon and label beneath).
- Below that: two small quiet cards side by side: "Recently closed" (3 items) and "Continue where you left off" (2 items with relative time like "12 min ago").
- A subtle greeting in secondary text: "Good afternoon, Alex".
No gradients, no photos, lots of whitespace.
```

---

## Prompt 5: Address bar focused with suggestions

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 5 - The address bar is focused and expanded (width 640px) with a sage focus ring (1.5px). The user typed "design auto la".

A rounded dropdown panel (14px radius, elevated surface) appears below with grouped results:
- Top row: search suggestion "design auto layout" with a search icon and an "Enter" chip.
- "Open tabs" section: 1 result with a "Switch to tab" label chip.
- "Bookmarks" section: 1 result with a star icon.
- "History" section: 2 results with a clock icon and visit times.
- "Search suggestions" section: 3 text suggestions.
At the bottom of the dropdown: a slim row of search shortcut chips (@web, @tabs, @bookmarks, @history). The first row is highlighted as selected. The rest of the browser is dimmed slightly. Sidebar is expanded behind it.
```

---

## Prompt 6: Workspace switcher popover

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 6 - Workspace switcher open from the sidebar's top selector.

A rounded popover (280px wide, 14px radius) anchored under the workspace selector listing 4 workspaces, each with a small rounded icon in a muted tint, name, and tab count: "Personal" (active, with a sage check icon), "Work", "Study", "Side Projects". Each row has a keyboard shortcut chip (Ctrl+1 to Ctrl+4).
At the bottom: a divider and two rows: "+ Create workspace" and "Manage workspaces" (settings icon).
Behind it, the expanded sidebar content is visible and dimmed slightly. Show a hover state on the "Work" row.
```

---

## Prompt 7: Create workspace modal

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 7 - "Create workspace" modal centered over the dimmed browser window.

Modal 440px wide, radius 14px, elevated surface. Contents: title "New workspace", a text input labeled "Name" (value "Reading"), an icon picker grid (12 Lucide-style icons in rounded 36px cells, one selected with a sage ring), a muted color tint picker (6 small circles in desaturated tones, one selected), a toggle row "Keep separate cookies and sessions" (on, sage toggle), and a toggle "Use a different theme tint" (off). Footer: ghost "Cancel" button and sage primary "Create workspace" button.
```

---

## Prompt 8: Tab context menu and hover states

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 8 - Right-click context menu on the tab "Project board" in the expanded sidebar.

Show a rounded context menu (14px radius, 240px wide, 6px padding) with 36px-tall items using Lucide icons and right-aligned shortcut chips:
Pin tab, Add to group >, Move to workspace >, Open in split view, Duplicate, Mute tab, Reload, divider, Copy link, Bookmark tab, divider, Close tab (Cmd+W), Close other tabs, Close tabs below.
Highlight "Open in split view" as hovered. The target tab shows a hovered state with a visible close button. Include a submenu fly-out for "Move to workspace" showing 3 workspace names.
```

---

## Prompt 9: Tab groups and drag-and-drop

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 9 - Sidebar showing tab groups and an active drag-and-drop interaction.

Groups: "Research" (expanded, 4 tabs, sage dot), "Trip Planning" (collapsed, shows a count badge "5" and stacked favicons), "Reading list" (collapsed).
A tab "Style guide" is being dragged: it appears as a slightly raised, lifted card with a subtle shadow and a 2-degree tilt, following the cursor, with a ghost placeholder gap in its original position. A sage 2px insertion line indicates the drop target inside the "Research" group, and the group header has a faint sage outline. Also show a drag-to-pin drop zone highlighted in the pinned grid area with the label "Drop to pin". Web content visible in the viewport.
```

---

## Prompt 10: Split-screen browsing (2 panes)

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 10 - Split view with two web pages side by side.

The viewport is divided into two rounded cards with an 8px gap and a draggable divider handle in the middle (small pill-shaped grip, sage on hover). Left pane: a generic design-notes page (simple grey blocks and headings). Right pane: a generic article page. The active pane has a subtle 1px sage border. Each pane has a slim 28px header with favicon, title, and small icons for swap panes, close split, and options.
In the sidebar, the two tabs in the split are visually linked: grouped with a small "split" icon bracket and both highlighted. In the toolbar, the split-view button is active (sage tint) and a small popover shows layout options: vertical split, horizontal split, 2x2 grid, with vertical selected.
```

---

## Prompt 11: Split-screen 2x2 grid variant

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 11 - Split view in a 2x2 grid layout with 4 panes (generic placeholder pages: an article, an image gallery, a mail-style list, a task board; no real brands) separated by 8px gaps, each pane a rounded card with a slim header. The top-right pane is active with a sage outline. Show the dividers' drag handles at the intersections. The sidebar is collapsed to the 56px icon rail to maximize space.
```

---

## Prompt 12: Bookmarks panel

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 12 - Bookmarks panel slides out from the sidebar as a 320px rounded floating panel next to the expanded sidebar.

Header: "Bookmarks" title, a search field with a search icon, and a "+" new folder icon. Content: folder tree with chevrons ("Design", "Dev", "Reading", "Tools"), with "Design" expanded showing 5 bookmarks with favicon, title, and domain in secondary text. One bookmark is hovered with edit and delete icons appearing. Footer: "Manage bookmarks" link and an import icon button. The sidebar bookmarks icon is highlighted as active.
```

---

## Prompt 13: History panel

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 13 - History panel as a 320px rounded floating panel beside the expanded sidebar.

Header: "History" title, a search field "Search history", and a "Clear data" ghost button with a trash icon. A filter chips row: All, Today, This week. Content grouped by day with sticky 11px uppercase labels: "Today", "Yesterday", "Last week". Each row: favicon, page title, domain in secondary text, and time on the right ("2:14 PM"). Show a hovered row with a "more" icon and one row selected via a checkbox.
```

---

## Prompt 14: Downloads popover

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 14 - Downloads popover anchored to the Downloads icon at the bottom of the expanded sidebar, opening upward.

Rounded popover (340px wide, 14px radius). Header "Downloads" with a "Clear" button. Items:
1. "design-tokens.zip" - in progress, thin sage progress bar at 64%, "12.4 MB of 19.2 MB - 8 sec left", with pause and cancel icons.
2. "Quarterly-report.pdf" - completed, "2.1 MB - Show in folder" link, file icon.
3. "wallpaper-4k.png" - completed.
4. "installer.dmg" - failed state with a muted red icon (#C9736D, used sparingly) and a "Retry" button.
Footer: "Open downloads folder" row.
```

---

## Prompt 15: Site info and permissions popover

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 15 - Site information popover opened from the lock icon in the address bar.

Rounded popover (320px, 14px radius) with: a header showing favicon, "example.com", and a "Connection is secure" row with a sage shield-check icon. Sections: "Permissions" with toggle rows (Camera - blocked, Microphone - ask, Notifications - allowed, Location - ask), each with a Lucide icon and a small select control. Then rows: "Cookies and site data" with a chevron, "Tracking protection: On" with a toggle, "Reader mode" row. Footer: "Site settings" ghost link. The expanded sidebar and a web page are visible behind it.
```

---

## Prompt 16: Command palette

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 16 - Command palette overlay (Cmd+K) centered over the dimmed browser window.

Palette 600px wide, radius 14px, elevated surface. Top: a large input with a search icon and the text "split". Results list grouped by "Actions", "Tabs", "Workspaces": rows with Lucide icons, labels like "Open in split view", "Switch to Work workspace", "Toggle sidebar", "New private window", each with monospace shortcut chips on the right. The first result is highlighted. Footer bar with hints: "Up/Down navigate", "Enter select", "Esc close".
```

---

## Prompt 17: Keyboard shortcuts reference

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 17 - A "Keyboard shortcuts" modal (720px wide, 14px radius) over the dimmed browser window, with a two-column grid grouped into sections: Tabs (new tab, close tab, reopen closed tab, next/previous tab, pin tab), Navigation (focus address bar, back, forward, reload), Sidebar and Workspaces (toggle sidebar Cmd+B, switch workspace Ctrl+1-4, new workspace), Split view (open split, swap panes, close split), General (command palette, find, zoom, settings). Shortcuts are displayed as small monospace keycap chips. Include a search field at the top and a "Customize" button.
```

---

## Prompt 18: Settings page (Appearance)

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 18 - Settings opened as an internal browser page (URL "hush://settings/appearance") in the viewport, sidebar expanded.

Left settings nav (220px) with items: General, Appearance (active), Sidebar and Tabs, Workspaces, Privacy and Security, Search, Shortcuts, Downloads, Advanced. Main content (max 720px, centered): section "Theme" with three selectable cards (Dark selected with a sage ring, Light, System), "Accent color" with 6 muted swatches, "Interface density" segmented control (Compact, Comfortable), "Sidebar position" segmented control (Left, Right), toggles: "Auto-hide sidebar", "Show tab previews on hover", "Rounded web content corners", and a "Sidebar width" slider. Each row has a title, a secondary description, and a control at the right, separated by hairlines.
```

---

## Prompt 19: Light theme main window

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: LIGHT. Warm neutral palette: window background #F2F1EF, sidebar #EAE9E6, surface #FFFFFF, elevated surface/menus #FFFFFF, hover #E2E1DE, active tab #FFFFFF with a 1px border rgba(0,0,0,0.06). No pure white chrome, keep it warm, soft and low-contrast.
- Borders/separators: 1px rgba(0,0,0,0.07). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.12)).
- Text: primary #1C1C1E, secondary #5F5F66, tertiary #8E8E96.
- Single restrained accent: muted sage #4F8F7F, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 19 - Same layout as the default main window (expanded sidebar, workspace selector "Personal", pinned grid, vertical tabs, "Research" group, bottom actions, centered address bar, a generic placeholder article page in the viewport) rendered in the LIGHT theme. Keep it warm, soft and low-contrast; no pure white chrome, no heavy shadows. Active tab is white with a hairline border and a sage left indicator.
```

---

## Prompt 20: Responsive narrow window

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 20 - Responsive behavior at a narrower desktop window width (1024x720, override the 1440x900 size for this frame).

The sidebar auto-collapses into the 56px icon rail. The toolbar compacts: the address bar narrows, and secondary icons (split view, extensions) move into a "more" overflow menu shown open as a small rounded popover. Show the web content adapting to the available width. Include a subtle toast at the bottom center: "Sidebar collapsed to fit window - Cmd+B to expand".
```

---

## Prompt 21: Empty states

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 21 - Elegant empty states in the sidebar and viewport of a freshly created workspace called "Reading".

Sidebar (expanded): the Pinned section shows a dashed 40px placeholder tile with the caption "Drag tabs here to pin"; the tab list is empty with a quiet Lucide icon, text "No tabs yet" and a ghost "Open a new tab" button. Viewport: a minimal centered empty state with a large soft outlined icon, heading "A fresh space to focus", secondary text "Open a tab, paste a link, or restore from another workspace", and two buttons: sage primary "New tab" and ghost "Restore tabs". Also show a small bookmarks empty-state card in the corner: "No bookmarks yet - Press Cmd+D to save this page".
```

---

## Prompt 22: Tab hover preview and tab states

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 22 - Hovering a tab in the expanded sidebar reveals a floating tab preview card (260px wide, 14px radius, elevated surface) to the right of the sidebar: a thumbnail screenshot of the page (16:10, rounded 8px), the page title, the full URL in secondary text, and a status row ("Playing audio" with a speaker icon, "Memory 84 MB"). In the sidebar, show tab states in the list: active, hovered, loading (small sage spinner replacing the favicon), audio playing (small speaker icon), muted, unread notification dot, and a suspended tab (title dimmed to tertiary with a moon icon).
```

---

## Prompt 23: Design system and component sheet

```text
Design a screen of "Hush", a native desktop web browser application (NOT a landing page, NOT a website). Show the real browser window UI at 1440x900 with macOS-style traffic-light window controls at top-left. Minimalist, modern, premium, distraction-free, inspired by the calm feel of vertical-tab browsers, with an original identity.

DESIGN SYSTEM
- Theme: Dark. Charcoal palette: window background #141415, sidebar #1A1A1C, surface #222225, elevated surface/menus #2A2A2E, hover #2C2C30, active tab #303034.
- Borders/separators: 1px rgba(255,255,255,0.06). No heavy shadows; menus use one soft shadow only (0 8px 24px rgba(0,0,0,0.35)).
- Text: primary #ECECEE, secondary #A0A0A8, tertiary #6B6B73.
- Single restrained accent: muted sage #7FB5A6, used only for active indicators, focus rings, toggles, primary buttons and small highlights. No gradients, no bright colors.
- Typography: Inter. 13px for tabs and UI, 12px secondary labels, 11px uppercase section labels with 0.06em tracking, 600 weight for headings. JetBrains Mono for keyboard shortcut chips.
- Icons: Lucide-style, 1.5px stroke, rounded caps, 16px in toolbar and sidebar, 14px inside tabs.
- Radius: 6px small, 10px medium (tabs, buttons, inputs), 14px large (menus, popovers, modals), 12px rounded corners on the web content viewport.
- Spacing: 4px grid. Sidebar width 264px expanded, 56px collapsed. Top toolbar height 40px. Tab row height 36px.
- Tabs are VERTICAL in the left sidebar. There is NO horizontal tab strip.
- The web content viewport floats as a rounded card inside the charcoal window frame with an 8px gap, so browser chrome feels subtle and content gets maximum space.
- Use realistic generic placeholder content, no lorem ipsum. Show exactly ONE browser window filling the whole frame; never nest a browser inside another browser or device frame. Any website shown in the viewport must be a generic, simple, uncluttered placeholder page that does NOT resemble or imitate any real website, brand or app (no look-alikes of any known site), and must never be styled as part of the browser UI (no dashboards, stat cards or charts inside the viewport unless the frame explicitly asks for it). This is a native desktop application window, not a webpage: no hero section, no marketing copy.

FRAME 23 - Design system reference board for the "Hush" browser (this one is NOT a browser window; use a dark charcoal canvas). Show neatly organized sections: color palette swatches (dark and light) with hex codes; typography scale (Inter sizes 11-24); a Lucide-style icon set grid (about 40 icons used in the browser: back, forward, reload, lock, star, split, sidebar, folder, pin, download, history, settings, plus, x, search, workspace, etc.); component states for sidebar tab rows (default, hover, active, loading, audio, suspended); pinned tile; workspace row; buttons (primary sage, secondary, ghost, icon); inputs and address bar (default, focused); toggles; segmented control; tooltip; context menu item; popover surface; keyboard shortcut chip; radius, spacing and elevation tokens. Clean documentation style, generous spacing. Ignore the "traffic-light window controls", "browser window" and "exactly ONE browser window" instructions for this frame.
```

---
