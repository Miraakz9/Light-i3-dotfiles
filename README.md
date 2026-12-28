# Light-i3-dotfiles

A lightweight and minimalistic desktop environment built around the **i3 window manager**.
This i3wm setup was made on Linux Mint 22.2 Zara XFCE. 

**Note:** This setup is still work in progress, It is meant to be as lightweight as possible while still looking aesthetically pleasing.

Scheduler used in this setup: scx_bpfland

![Light i3 Desktop](wallpapers/2026-08-28_17-36.png)

## Features

-  i3 window manager
-  Polybar
-  Rofi application launcher
-  Picom compositor
-  i3lock (optional)
-  Alacritty terminal
-  Dunst notifications
-  Redshift night mode
-  Game mode
-  Wallpaper collection
-  Fastfetch configuration
-  Volume and media controls
-  Brightness controls
-  Screenshot utilities
-  Lightweight and keyboard-driven workflow

## Installation

Clone the repository:

```bash
git clone https://github.com/Miraakz9/Light-i3-dotfiles.git
cd Light-i3-dotfiles
```
## Manual Arch Linux Installation

Assuming you are running a fresh Arch Linux installation, clone this repository and install the required packages.

### 1. Install Xorg and dependencies

```bash
sudo pacman -S xorg-server xorg-xinit xorg-xrandr xorg-xset xorg-xprop xorg-xdpyinfo xdotool
```

### 2. Install graphics drivers

For Intel graphics:

```bash
sudo pacman -S mesa
```

### 3. Install the window manager and status bar

```bash
sudo pacman -S i3-wm i3status
```

### 4. Install additional utilities

```bash
sudo pacman -S rofi polybar picom
sudo pacman -S alacritty dunst feh thunar
```

Other required packages are listed in the `packages.txt` file.

### 5. Display Manager (Optional)

You can optionally install a display manager to handle graphical login sessions.


## Auto install everything for fresh i3wm installation

Auto installer for fresh i3wm installation is untested.

```bash
chmod +x install.sh
./install.sh
```
The installer will install the required dependencies and deploy the main configuration files.

Note: This install script is designed for Linux Mint / Ubuntu-based systems, please manually move the Polybar scripts to their respective locations as shown in the Polybar config. Mod+D to view keybinds.

**Use [Gogh](https://gogh-co.github.io/Gogh/) for terminal themes.**
