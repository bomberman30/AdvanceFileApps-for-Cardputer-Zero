# Advance File Apps for Cardputer Zero

A dual-pane file manager, app manager, USB mounter and web file server for the M5Stack Cardputer Zero.

By Bomberman30

## Features

### File manager
- Two panes: copy, move, cut and paste, rename, delete, multi-select.
- Conflict dialog for existing files: Overwrite, New name, Skip or Cancel.
- Progress bar for copy and move.
- Show or hide hidden files, install `.deb` packages.

### Apps
- List and search installed packages.
- Uninstall, or uninstall and purge config.
- Back up an installed app as a `.deb` in `home/debs`.

### USB drives
- Mount, unmount and open external drives.
- NTFS needs the kernel `ntfs3` driver or the `ntfs-3g` package.

### WebUI
1. Connect the Cardputer to WiFi and select **Start WebUI**.
2. Open the address shown on screen and enter the PIN.
3. Browse, upload (drag and drop), download and delete files.

Keep the display on while using it (**Settings > Screen > DarkTime > 0**).

> **Security:** WebUI uses unencrypted HTTP. Use it only on a trusted network. It locks after 10 wrong PIN attempts.

## Controls

Arrows are `Z X C F` (with `fn`).

### File manager
| Key | Action |
|---|---|
| `4` / `Space` | Mark |
| `5` / `P` | Copy to other pane |
| `6` | Move to other pane |
| `7` / `Tab` | Switch pane |
| `8` / `O` | Options menu |
| `T` / `V` | Cut / Paste |
| `R` / `D` | Rename / Delete |
| `A` / `U` | Mark all / Clear marks |
| `H` / `I` | Hidden files / Install `.deb` |
| `Esc` | Main menu |

In the rename window, `Tab` switches between typing and cursor mode.

### Apps
| Key | Action |
|---|---|
| `4` / `Enter` | App menu |
| `5` | Uninstall |
| `6` | Back up |
| `7` | Search |
| `8` | Open backup folder |
| `Tab` | User-installed / all packages |

### USB drives
`Enter` mount or unmount, `O` open, `R` refresh.

