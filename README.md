<div align="center">

# 🪟 suckless — dwm · st · dmenu
### Patched dwm 6.5, st 0.9.2 and dmenu 5.3 for Arch-Based Distributions, Coloured by pywal

[![suckless](https://img.shields.io/badge/suckless-dwm_6.5_%7C_st_0.9.2_%7C_dmenu_5.3-1177AA?style=flat&logo=suckless&logoColor=white)](https://suckless.org/)
[![C](https://img.shields.io/badge/Language-C-A8B9CC?style=flat&logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![X11](https://img.shields.io/badge/Display-X11-F28834?style=flat&logo=xdotorg&logoColor=white)](https://www.x.org/)
[![Arch Linux](https://img.shields.io/badge/Target-Arch_Linux-1793D1?style=flat&logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Bash](https://img.shields.io/badge/Scripts-Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

<br/>

<p align="center">
  <b>A dwm desktop built from source — window manager, terminal and launcher with the patches already applied and pywal colours.</b><br/>
  Seven dwm patches (gaps, fibonacci layouts, swallow, attachbottom, alwayscenter, urgent borders, xrdb) are in the source tree; <code>install.sh</code> compiles and installs dwm, st and dmenu with <code>make clean install</code>.
</p>

</div>

---

## 📌 Executive Summary

A configuration of **dwm** (Dynamic Window Manager) for Arch-based Linux distributions — rolling release, version 0.1. The repository carries the sources of dwm 6.5, st 0.9.2 and dmenu 5.3 with their `config.h` files, the seven dwm patches (already applied, so there is no need to patch), the `dwmbar2` status-bar script and an installation script that builds and installs all three programs.

Colours come from **pywal**: each `config.h` includes a header generated in `~/.cache/wal/`, so the bar, borders, terminal and launcher follow the wallpaper palette, and the xrdb patch lets dwm reload colours from X resources at runtime. Compiled binaries and object files are committed as well (the `sync` helper commits every change); `make clean install` rebuilds everything from source.

---

## ⚙️ Internals

### Applied dwm patches

| Patch | File in `patches/` | Effect in this build |
|---|---|---|
| urg-border | `dwm-6.1-urg-border.diff` | Urgent windows get their own border colour (`SchemeUrg`) |
| alwayscenter | `dwm-alwayscenter-20200625-f04cac6.diff` | Floating windows open centred on their monitor |
| attachbottom | `dwm-attachbottom-6.3.diff` | New windows attach at the bottom of the stack instead of becoming master |
| fibonacci | `dwm-fibonacci-5.8.2.diff` | `spiral` and `dwindle` layouts (`fibonacci.c`) |
| swallow | `dwm-swallow-6.3.diff` | A terminal (`st-256color`) is swallowed by the GUI program it launches |
| uselessgap | `dwm-uselessgap-20211119-58414bee958f2.diff` | 4 px gaps between windows (`gappx`) |
| xrdb | `dwm-xrdb-6.4.diff` | Colours reloadable from X resources (`dwm.normbgcolor`, `dwm.selbordercolor`, …) |

### Configuration at a glance

| Setting | Value |
|---|---|
| Modifier | Super (`Mod4Mask`) |
| Fonts | 0xProto Nerd Font, size 9 (dwm bar, dmenu) · `monospace:size=9` (st) |
| Bar | Top, visible; nine Nerd Font glyph tags |
| Border · gap · snap | 1 px · 4 px · 32 px |
| Layouts | tile (default), floating, monocle, spiral, dwindle |
| Master area | `mfact 0.55`, `nmaster 1`, size hints ignored (`resizehints = 0`) |
| Rules | Gimp floats · zen-browser opens on tag 9 · `st-256color` is the swallowing terminal · xev's "Event Tester" never swallows |
| Colour headers | `my_colors.h` (dwm) · `colors-wal-st.h` (st) · `colors-wal-dmenu.h` (dmenu), all from `~/.cache/wal/` |

---

## ⌨️ Usage

### Keybindings (`Mod` = Super)

| Keys | Action |
|---|---|
| `Mod + Return` | st |
| `Mod + Shift + Return` | kitty — the same chord also runs `zoom` (swap with master) |
| `Mod + z` | `dmenu_run` with the pywal palette |
| `Mod + p` / `Mod + Shift + p` | zen-browser / qutebrowser |
| `Mod + n` | newsboat in st |
| `Mod + Tab` / `Mod + k` | Focus next / previous window |
| `Mod + h` / `Mod + l` | Shrink / grow the master area (±0.05) |
| `Mod + i` / `Mod + d` | More / fewer windows in master |
| `Mod + t` · `f` · `m` · `x` · `c` | Tile · floating · monocle · spiral · dwindle |
| `Mod + Space` / `Mod + Shift + Space` | Previous layout / toggle floating |
| `Mod + q` / `Mod + Shift + q` | Close window / quit dwm |
| `Mod + b` | Toggle the bar |
| `Mod + 1–9` | View tag (`+ Shift` move window, `+ Ctrl` toggle view, `+ Ctrl + Shift` toggle tag) |
| `Mod + 0` / `Mod + Shift + 0` | View all tags / put the window on all tags |
| `Mod + Shift + Tab` | Previous tag set |
| `Mod + ,` / `Mod + .` | Focus previous / next monitor (`+ Shift` sends the window) |
| `Mod + F5` | Reload colours from X resources (xrdb patch) |
| `Mod + r` | `redshift_toggle` — redshift with a fixed location from `config.h` |
| `Mod + Shift + End` · `Home` · `Insert` | Power off · reboot · hibernate (`systemctl`) |
| Brightness keys · volume keys | `brightnessctl set 1%+ / 1%-` · `pamixer` ±1 and mute toggle |
| `Print` / `Shift + Print` | flameshot full screen (saved to `~/pix/Screenshot/`) / region (`flameshot gui`) |
| `Mod + o` · `u` · `w` · `s` · `Shift + i` | Personal scripts and apps outside this repository: screen rotation, `open-url.sh`, `dwmstyle`, `share`, Inkscape AppImage |

### Status bar — `dwmscripts/dwmbar2`

Writes the bar text with `xsetroot -name` once per second: RAM in use (`free -h`), the average charge of `BAT0` and `BAT1`, volume or mute state (`pactl`), backlight percentage, date and 12-hour time. CPU, disk and temperature blocks are included but commented out. The loop backgrounds itself, so the script can be started from `~/.xinitrc` before `exec dwm`.

---

## 🗂️ Repository Structure

```
suckless/
├── install.sh          # dependency check, then `sudo make clean install` in dwm/, st/, dmenu/
├── dwm/                # dwm 6.5 with the seven patches applied
│   ├── config.h        # active configuration (identical to config.def.h)
│   ├── fibonacci.c     # spiral / dwindle layouts
│   ├── dwm.c, drw.c, util.c, …   # sources (+ *.orig files left by patching)
│   └── dwm, *.o        # committed build output
├── st/                 # st 0.9.2 — config.h includes pywal's colors-wal-st.h
├── dmenu/              # dmenu 5.3 (+ dmenu_run, dmenu_path, stest) — colors-wal-dmenu.h
├── patches/            # the seven dwm .diff files listed above
├── dwmscripts/
│   └── dwmbar2         # xsetroot status-bar loop
└── sync                # maintainer helper: commit all changes, pull --rebase, push
```

---

## 🚀 Quick Start Guide

### 1. Install dependencies

```bash
sudo pacman -S --needed git make gcc xorg xorg-xinit libx11 libxft libxinerama \
    brightnessctl pamixer flameshot feh ttf-0xproto-nerd
```

These are the dependencies `install.sh` checks for, plus the 0xProto Nerd Font used by dwm and dmenu. Also install **pywal** (the `wal` command, listed as `python-pywal` in `install.sh`), which generates the colour headers; it is not available from the official Arch repositories.

### 2. Clone into `~/suckless`

```bash
git clone https://github.com/5aranx/suckless.git ~/suckless
cd ~/suckless
```

`install.sh` builds from `$HOME/suckless/{dwm,st,dmenu}`, so the repository must live in your home directory under that name.

### 3. Generate colours and point the includes at them

The colour headers are included by absolute path from the original build machine. Generate a palette, then rewrite those paths to your own home directory:

```bash
wal -i /path/to/wallpaper.jpg
sed -i "s|/home/[^/]*/\.cache/wal|$HOME/.cache/wal|" dwm/dwm.c dwm/config.h st/config.h dmenu/config.h
```

`wal` writes `colors-wal-st.h` and `colors-wal-dmenu.h` to `~/.cache/wal/`. dwm additionally needs `~/.cache/wal/my_colors.h`, the output of a custom pywal template that is **not** part of this repository. It must define `norm_fg`, `norm_bg`, `norm_border`, `sel_fg`, `sel_bg` and `sel_border` as writable `char` arrays plus the `colors` table for `SchemeNorm`, `SchemeSel` and `SchemeUrg`, and it needs an include guard because both `dwm.c` and `config.h` include it.

### 4. Build and install

```bash
chmod +x install.sh
./install.sh
```

`install.sh` checks each dependency with `command -v` and exits at the first one it cannot resolve. Several entries are package names rather than commands (`xorg`, `xorg-xinit`, `libx11`, `libxft`, `libxinerama`, `python-pywal`), so the check stops at `xorg` even when everything is installed. In that case run the build step the script would have run:

```bash
for p in dwm st dmenu; do (cd ~/suckless/$p && sudo make clean install); done
```

The binaries are installed to `/usr/local/bin` (`PREFIX` in each `config.mk`).

### 5. Start dwm

Restart your X session or run `startx`. For `startx`, start the bar and then dwm from `~/.xinitrc`:

```sh
~/suckless/dwmscripts/dwmbar2
exec dwm
```

---

## 🙏 Acknowledgements

- **dwm**, **st** and **dmenu** are developed by the [suckless.org](https://suckless.org/) community. Upstream copyright and license terms are in each project's LICENSE file at suckless.org; those files are not included in this repository.
- dwm patches from [dwm.suckless.org/patches](https://dwm.suckless.org/patches/): urg-border (Alexander Huemer), swallow (Tom Schwindl), uselessgap (cirala), xrdb (NekoCWD), alwayscenter, attachbottom and fibonacci.
- [pywal](https://github.com/dylanaraps/pywal) generates the colour headers.

---

<div align="center">
  <sub>dwm, st and dmenu — patched, compiled from source, coloured by pywal.</sub><br/>
  <b>Made by Saransh Singh</b>
</div>
