# Herdr layouts

Custom workspace layouts for the [Herdr](https://herdr.dev) desktop app. Each layout lives in its own folder with a recipe, preview, and configuration files matching `~/.config/herdr-app/`.

## Herdr Tree

Herdr Tree extends Herdr's default workspace with a tree-structured Spaces sidebar—rounded cards per machine, avatar-free tree lines from each machine icon, and nested git worktrees—paired with the low-contrast dark `2026-dark` theme. See the [recipe](herdr-tree/RECIPE.md) and [preview](herdr-tree/preview.png).

To install, copy [`herdr-tree/layouts/`](herdr-tree/layouts/), [`herdr-tree/mods/`](herdr-tree/mods/), and [`herdr-tree/themes/`](herdr-tree/themes/) into `~/.config/herdr-app/`, then select **Herdr Tree** in Herdr's layout picker (`Ctrl+Shift+L` / `Cmd+Shift+L`).

For companion mods (`git-review`, `yazi-bridge`, standalone `spaces-tree`, and per-space terminal wallpapers via `space-walls`), see [herdr-mods](https://github.com/yakovlevs01/herdr-mods).
