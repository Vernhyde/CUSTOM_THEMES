<div align="center">

# Vernhyde Amber — Dual-State Theme & Syntax Architecture

**Eye-safe Dark Charcoal (`#0d0f11`) & Warm Parchment Light (`#f4e6d2`) theme suite across Zed, Ghostty, Fish, KDE Plasma, Firefox, Discord, and Android.**

[![Live Interactive Preview](https://img.shields.io/badge/Live_Interactive_Preview-Vernhyde_Amber-e5a93d?style=for-the-badge&labelColor=0d0f11)](https://vernhyde.github.io/CUSTOM_THEMES/)
[![Artist Palette Sheet](https://img.shields.io/badge/Artist_Palette_Sheet-Canonical_Flats-b55400?style=for-the-badge&labelColor=26181c)](https://vernhyde.github.io/CUSTOM_THEMES/#character-palette)
[![Discord Contact](https://img.shields.io/badge/Discord-@vernhyde-ffa72e?style=for-the-badge&labelColor=0d0f11)](https://discord.com)

</div>

---

## Visual Overview (Dark & Light Mode)

![Vernhyde Amber Theme Preview](assets/preview.png)

> **Interactive Swatch & Artist Reference:** Open the **[Live GitHub Pages Spec Sheet](https://vernhyde.github.io/CUSTOM_THEMES/)** to toggle between Split View, Dark Mode, and Light Mode, copy any of the 64 UI swatches, or jump straight to the **[Canonical Character Color Palette](https://vernhyde.github.io/CUSTOM_THEMES/#character-palette)** for artwork commissions.

---

## Canonical Character Color Palette (Locked — Artist Reference)

Immutable character flats used across artwork and commissions. Never modify these values for UI or terminal tuning.

| Feature / Material | Hex | Group | Artist & Shading Notes |
| :--- | :--- | :--- | :--- |
| **Horn** | `#8d6655` | Anatomy | Warm ochre-brown; keep warmer than Light Fur (`#997b73`) under cool lighting |
| **Skull** | `#ffe3bb` | Anatomy | Warm bone cream (not pure white) |
| **Light Fur** | `#997b73` | Fur | Muted warm mauve-taupe primary light fur |
| **Dark Fur** | `#6f534c` | Fur | Deep muted earth umber |
| **Fur Grey** | `#afabaa` | Fur | Neutral warm light grey |
| **Palm & Hoof** | `#593d45` | Anatomy | Muted dark plum-brown; separate from suit via matte/keratin texture contrast |
| **Eye Color** | `#fee344` | Focal | High-vis warm gold-yellow; keep bright/unmuddied in shadows |
| **Sigil Gold** | `#ffa72e` | Focal | Saturated warm amber-gold accent / sigil glow |
| **Flesh Gradient Light** | `#8f2041` | Flesh | Outer / lit crimson-wine stop of flesh gradient |
| **Flesh Gradient Dark** | `#4a061a` | Flesh | Deep oxblood / recessed cavity stop of flesh gradient |
| **Suit Jacket** | `#4b2b31` | Attire | Deep burgundy-plum suiting |
| **Suit Pants** | `#3e2c30` | Attire | Darker muted plum-charcoal suiting; separates cleanly below Suit Jacket |

---

## Master UI & Syntax Palette Architecture

* **Canvas Rule:** `BG0 Base` (`#0d0f11` / `#f4e6d2`) is the sole main editor, terminal, and window canvas. `BG1` and `BG2` are strictly elevated UI surfaces, active-line tints, and selection/diff highlights.
* **Vivid Tier:** `Dark Vivid` and `Light Vivid` hold the richer, higher-saturation accent tier (ANSI `9`–`15` and emphasized tokens) without crossing into harsh neon.

| Token / System Role | Dark Base | Dark Vivid | Light Base | Light Vivid | Palette Source & Exact Role Assignment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BG0 (Main Canvas Only)** | `#0d0f11` | `#111417` | `#f4e6d2` | `#e8d5bc` | Main Canvas (Base) / Subtle Recessed Tab Strip (Vivid) |
| **BG1 (Elevated UI / Panels)** | `#16191d` | `#1f2329` | `#eedcc5` | `#dfd0ba` | Active Line, Sidebars, Panels, Nav Bars (`#16191d` = Dark ANSI 0) |
| **BG2 (Selection / Diff Tint)** | `#26181c` | `#4b2b31` | `#e5cdab` | `#d4c0a5` | Selection Background (Vivid), Diff/Highlight Tint |
| **UI Border / Inactive Chrome** | `#3a3235` | `#53383d` | `#c4b097` | `#997b73` | Split Borders, Inactive Tabs (`#3a3235` = Light ANSI 7) |
| **Original Dark Earth** | `#6f534c` | `#593d45` | `#6f534c` | `#593d45` | Dark Nav Bar, Subtle UI Badges, Fold Markers |
| **Comment / Muted FG (ANSI 8)** | `#8a8280` | `#afabaa` | `#6f534c` | `#53383d` | Comments, Autosuggestions, ANSI 8 (Base) |
| **Doc Comment / Subtext** | `#997b73` | `#a8845e` | `#825c38` | `#5e4026` | Docstrings (`///`, `//!`), Secondary Subtext |
| **Primary Foreground** | `#dcdcdc` | `#ffe3bb` | `#26181c` | `#16191d` | Default Text, Variables, Types (Dark ANSI 7/15, Light ANSI 0/15) |
| **Primary Accent (Cursor / KW)** | `#e5a93d` | `#ffa72e` | `#b55400` | `#d65a00` | Keywords, Cursor, Focus Borders |
| **Canyon Ochre (Attributes)** | `#e67e45` | `#ff8243` | `#b04818` | `#c43e14` | Rust Attributes (`#[...]`), Derive Traits, Meta |
| **ANSI 1 / 9 — Red (Crimson)** | `#d9385a` | `#ff5277` | `#b81d3d` | `#cf1f45` | Macros (`info!`), `self`, Errors, Git Deletions |
| **ANSI 2 / 10 — Green (Moss)** | `#5f7a50` | `#7cb858` | `#3b5e2b` | `#3c7322` | Strings, Text Literals, Git Additions |
| **ANSI 3 / 11 — Yellow (Amber)** | `#e5a93d` | `#fee344` | `#b55400` | `#966400` | Commands (ANSI 3), Numbers, Booleans, Constants (ANSI 11) |
| **ANSI 4 / 12 — Blue (Ochre)** | `#c87a53` | `#f2935c` | `#6e4228` | `#9c4119` | Properties (Base / ANSI 4), Functions (Vivid / ANSI 12) |
| **ANSI 5 / 13 — Magenta (Plum)** | `#a85c72` | `#de6b8e` | `#8c3852` | `#b52d5c` | Rust Lifetimes (`'a`), Loop Labels (`'label`) |
| **ANSI 6 / 14 — Cyan (Slate)** | `#5a9aa8` | `#63c7db` | `#1f6878` | `#0f758a` | Flags, Escape Chars (`\n`), Enum Variants, Regex |

---

## Fish Shell Setup (Dynamic Light/Dark ANSI Binding)

Maps Fish syntax and completion pager colors to terminal ANSI slots so Fish automatically follows Ghostty's Light/Dark theme switch without hardcoded Dark-mode hexes. Run once in Fish:

```fish
mkdir -p ~/.config/fish/conf.d && printf '%s\n' \
'# Vernhyde Amber — Dynamic ANSI Fish Theme (follows Ghostty Light/Dark)' \
'set -g fish_color_normal normal' \
'set -g fish_color_param normal' \
'set -g fish_color_command yellow --bold' \
'set -g fish_color_keyword yellow' \
'set -g fish_color_cwd yellow' \
'set -g fish_color_cwd_root red' \
'set -g fish_color_user yellow' \
'set -g fish_color_host yellow' \
'set -g fish_color_host_remote green' \
'set -g fish_color_quote green' \
'set -g fish_color_option cyan' \
'set -g fish_color_redirection cyan' \
'set -g fish_color_escape cyan' \
'set -g fish_color_end blue' \
'set -g fish_color_operator brblue' \
'set -g fish_color_error red' \
'set -g fish_color_status red' \
'set -g fish_color_comment brblack' \
'set -g fish_color_autosuggestion brblack' \
'set -g fish_color_valid_path bryellow --underline' \
'set -g fish_color_cancel -r' \
'set -g fish_color_history_current --bold' \
'set -g fish_color_selection --reverse' \
'set -g fish_color_search_match --reverse --bold' \
'set -g fish_pager_color_progress brblack' \
'set -g fish_pager_color_prefix yellow --bold --underline' \
'set -g fish_pager_color_completion normal' \
'set -g fish_pager_color_description brblack' \
'set -g fish_pager_color_selected_background --reverse' \
'set -g fish_pager_color_selected_prefix --bold --underline' \
'set -g fish_pager_color_selected_completion normal' \
'set -g fish_pager_color_selected_description normal' \
> ~/.config/fish/conf.d/vernhyde_amber.fish \
&& set -eU fish_color_command fish_color_cwd fish_color_host fish_color_operator fish_color_user 2>/dev/null \
; source ~/.config/fish/conf.d/vernhyde_amber.fish
