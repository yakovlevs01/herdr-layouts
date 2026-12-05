# Herdr Tree

Herdr's new main layout (0.1.19+: tab, header and program as one surface, no status row) with a tree-structured Spaces sidebar and the `2026-dark` palette. Spaces are grouped into rounded cards per machine, hanging off guide lines dropped from each machine's icon, with linked git worktrees nested one level deeper under their checkout.

![Herdr Tree layout showing rounded machine cards with tree guide lines in the left sidebar, agents list below, and dark terminal panes](preview.png)

## What you see

- **Left sidebar (`268px`, folds to a rail, max `480px`):** everything from Herdr's `main` except the Spaces part.
  - `46px` top row: search field and sidebar button (shipped `sheet-side`, `part: top`).
  - **Spaces** (`sheet-side-tree`, weight `1.3`) over **Agents** (shipped `sheet-side`, weight `0.7`), `min 90px` each.
  - Inside **Spaces**, each machine (`This computer` and every remote one) is a `10px`-rounded `surface` card with a `1px` `border`, a `30px` header (icon, name, `+`, status dot, chevron), and `1px` guide lines (`dim` at 60% alpha) from `x = 14px` to space pills at `x = 26px`; worktrees hang off a line at `x = 38px` with pills at `x = 50px`.
  - `32px` footer: machines menu and Settings (shipped `sheet-side`, `part: foot`).
- **Work area:** shipped `sheet-tabs` tab bar, the rounded sheet with `sheet-pane` headers (folder and branch, colored by the running program), and the Files / Changes panel, exactly as in `main`.
- **Theme (`2026-dark`):** `#121314` background, `#bbbebf` foreground, `#276782` selection, `#79c0ff` accent, `#33363a` border, `#8b949e` muted text, GitHub-dark-inspired ANSI colors.

## How it behaves

- Click a machine card header to fold or unfold it. Click a space to switch, right-click for the stock space menu, drag within a machine to reorder.
- Worktrees nest under their main checkout; rows show only unusual git metadata (other repo, non-`main`/`master` branch, `↑N` / `↓N`).
- Settings › Look shows the layout's options: pane gaps, sidebar button (rail or hide), helpers, and **Space marks** with an extra `None` choice (the default here: no dot or letter in the tree, numbers on the rail). `Color` and `Letter` work as in `main`.
- Pairs with the optional [Space walls mod](https://github.com/yakovlevs01/herdr-mods/tree/main/space-walls) for per-space translucent terminal wallpapers.

## Built from

- Copy `layouts/herdr-tree.json` into `~/.config/herdr-app/layouts/`, `mods/sheet-side-tree/` into `~/.config/herdr-app/mods/`, and `themes/2026-dark.json` into `~/.config/herdr-app/themes/`.
- `layouts/herdr-tree.json` is Herdr `0.1.20`'s `main` with three changes: the `spaces` block shows `{"mod": "sheet-side-tree", "props": {"part": "spaces"}}`, `options.space_marks` gains `none` (default), and the root sets `"theme": "2026-dark"`.
- `mods/sheet-side-tree/` is a clone of Herdr `0.1.20`'s `sheet-side`; only `spaces.js` draws differently (see [Spaces tree](https://github.com/yakovlevs01/herdr-mods/tree/main/spaces-tree)).

## Watch out

- Herdr overwrites built-in layouts on startup, so keep the file named `herdr-tree.json` (not `main.json`).
- Herdr updates its `main` and `sheet-side`, not these clones. After an update, compare them with the new shipped files and carry changes over.
- The root `"theme": "2026-dark"` wins over your `settings.json` theme; remove it to follow yours.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/sheet-side-tree` passes.
- `herdr-app do layout.switch --name herdr-tree` shows the new Herdr layout in `2026-dark` with machine cards and tree lines in Spaces.
- Folding a card, switching spaces, dragging to reorder, folding the sidebar to a rail, and changing Space marks in Settings › Look all work.
