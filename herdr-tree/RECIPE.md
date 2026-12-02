# Herdr Tree

Herdr's main workspace rebuilt around a tree-structured Spaces sidebar and the `2026-dark` palette. Spaces are grouped into rounded cards per machine without avatars, hanging off vertical guide lines dropped from each machine's icon, with linked git worktrees nested one level deeper under their checkout.

![Herdr Tree layout showing rounded machine cards with tree guide lines in the left sidebar, agents list below, and dark terminal panes](preview.png)

## What you see

- **Left sidebar (`268px`, collapsible down to `44px`, max `480px`, `chrome` background):**
  - `46px` brand/title drag area (`workspace-chrome`).
  - Split `1:1` vertical stack (`min 90px` each) with **Spaces** (`spaces-tree`) on top and **Agents** (`agents`) below.
  - Inside **Spaces**, each machine (`This computer` and every connected remote machine) renders as its own `10px`-rounded `surface` card with a `1px` `border`, `30px` header (machine icon, name, `+` button, `6px` status dot, collapse chevron), and `1px` vertical guide lines (`dim` at 60% alpha) dropping from `x = 14px` to space pills at `x = 26px`, plus nested git worktree lines at `x = 38px` / pills at `x = 50px`.
  - `69px` footer (`workspace-chrome` with `props.footer: true`) for Settings and machine controls.
- **Main workspace column (`canvas` background, `1px` `border` dividers):**
  - `42px` tab bar (`tabs`, window drag area) with new-tab and Files/Changes panel buttons.
  - Center body (`8px` padding, `8px` gap) with `10px`-rounded terminal pane cards (`1px` `border`, `1px` `accent` focus ring `#79c0ff`, `30px` always-visible top `pane` header, `14px × 12px` terminal padding, `lone: true` framing even for a single pane) and an expandable right panel (`368px`, `280px–900px`, hidden by default) holding stacked `files` and `changes` views.
  - `28px` bottom status bar (`workspace-status`).
- **Theme (`2026-dark`):** `#121314` terminal background, `#bbbebf` foreground and cursor, `#276782` selection, `#79c0ff` accent, `#33363a` border, `#8b949e` muted text, and GitHub-dark-inspired 16 ANSI colors.

## How it behaves

- Click a machine card header to fold or unfold its spaces (persisted in `localStorage`). Click a space pill to switch (`space.select`), right-click for the stock space menu, or drag within the same machine to reorder.
- Linked git worktrees automatically nest beneath their main checkout space on the same machine, and space rows show only non-default git metadata (repo name if distinct, non-`main`/`master` branch, green `↑N` ahead, red `↓N` behind).
- Narrowing the sidebar below `160px` switches Spaces to a compact `32px` numbered rail with machine status badges and agent attention dots (`●` for `blocked` or `done`, `·` otherwise).
- Agents list, tabs, split panes, pane headers, Files, Changes, and status bar follow standard Herdr behavior. Working agents show the stock spinner; blocked and finished agents surface in the Agents list and pane headers.
- Pairs cleanly with the optional [Space walls mod](https://github.com/yakovlevs01/herdr-mods/tree/main/space-walls) to add per-space translucent terminal wallpapers on this layout.

## Built from

- Copy `layouts/herdr-tree.json` into `~/.config/herdr-app/layouts/`, `mods/spaces-tree/` into `~/.config/herdr-app/mods/`, and `themes/2026-dark.json` into `~/.config/herdr-app/themes/`.
- `layouts/herdr-tree.json` is cloned from Herdr `0.1.14`'s `main` layout, replacing the `spaces` block's `content.mod` with `"spaces-tree"`, setting `"theme": "2026-dark"`, and framing terminal panes with `radius: 10`, `gap: 8`, `lone: true`, `terminal_padding: [14, 12]`, `titlebar: "none"`, and `traffic_lights: [12, 16]`.
- Shipped mods kept as-is: `workspace-chrome` (brand + `footer: true`), `agents`, `tabs`, `pane`, `files`, `changes`, `workspace-status`, and `menu` (opened on right-click from `spaces-tree`).
- Custom mod `mods/spaces-tree/` (`main.js`, `mod.json`): adapted from Herdr `0.1.14`'s `spaces` mod; calls `spaces`, `machines`, `panes`, `run`, `openOverlay`, `exec`, `hc`, `theme`, `watchFolder`, `window`, and `layout`, runs `git` (`--no-optional-locks -c core.fsmonitor=false`) and `hc machine ls/rm/add --json`, and reuses icons from `mods/workspace-chrome/`.
- Custom theme `themes/2026-dark.json`: defines `background`, `foreground`, `selection`, `cursor`, 16 `ansi` colors, and `colors` (`accent`, `border`, `muted`).

## Watch out

- Herdr overwrites built-in layouts on startup, so keep the layout named `herdr-tree.json` (not `main.json`).
- `spaces-tree` relies on SVG icons in Herdr's shipped `mods/workspace-chrome/` and the shipped `menu` overlay for right-click menus.
- Because `herdr-tree.json` sets `"theme": "2026-dark"` on the root node, it uses the dark palette regardless of system appearance; remove the `"theme"` key if you prefer your `settings.json` theme.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/spaces-tree` passes.
- Selecting **Herdr Tree** (`herdr-app do layout.switch --name herdr-tree`) renders the `2026-dark` palette, rounded machine cards with tree lines in the Spaces sidebar, and framed terminal panes.
- Folding a machine card, switching spaces, dragging a space to reorder, and opening Files/Changes/split panes all work as expected.
