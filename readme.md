# picom-gui

A YAD (GTK) based graphical configuration manager for **picom-ftlabs**, focused on
animations, blur, shadows, fading, and window opacity.

This tool edits an existing picom configuration file using an external parser
(`sedscripts`) and provides a modular notebook-style GUI.

---

## ⚠️ Important Notes

- This project is **NOT** an AUR package (yet)
- It is intended to be **built from source**
- Some dependencies must be built manually first
- This GUI is designed specifically for **picom-ftlabs**

---

## Dependencies

The following must be installed **before** building or running `picom-gui`:

### Required
- **picom-ftlabs-git**  
  (fork of picom with animation support)
- **yad** (GTK dialog toolkit)
- **sed**
- **bash**
- **bc**
- **sedscripts** (custom config parser)

### sedscripts (mandatory)

`sedscripts` is **not available in official repos or AUR** and must be built from
the author’s repository.

---

## Build Order (IMPORTANT)

You **must** build and install dependencies in the correct order.

### 1️⃣ Build and install `sedscripts`

```bash
git clone https://github.com/rdbhvr-001/sedscripts.git
cd sedscripts
makepkg -si 
```

**Verify Installation**

```bash
which sedscripts
#output : /usr/bin/sedscripts
```

### Build and Install `picom-ftlabs-git`
Using an AUR helper, you can directly install picom-ftlabs-git, which is a dependency for picom-gui. You can also alternatively install any picom fork which supports the features of picom-ftlabs-git.

```bash
paru(or)yay -S picom-ftlabs-git #or any other similar forks
```

### Build and Install picom-gui
```bash
git clone https://github.com/rdbhvr-001/picom-gui.git
cd picom-gui
makepkg -si
```
## sedscripts Installation

`sedscripts` is a required dependency for picom-gui and must be installed
before building or running picom-gui.

It is not available in official repositories or AUR and must be built
manually from the source repository.

### Build and Install

Clone the repository:

  git clone https://github.com/rdbhvr-001/sedscripts.git

Enter the directory:

  cd sedscripts

Build and install the package:

  makepkg -si

### Verify Installation

After installation, verify that the command is available:

  which sedscripts

Expected output:

  /usr/bin/sedscripts

### Notes

- sedscripts provides safe key–value parsing and replacement utilities.
- picom-gui will not run without sedscripts installed.
- If sedscripts is updated, picom-gui does not need to be rebuilt.

### Simple Usage : picom-gui

> [!NOTE]
> It is recommended to have your picom.conf file at this location : `~/.config/bspwm/bspwm.d/picom.conf` else, you would have to specify the configuration path every time. 

You can either symlink actual picom.conf at that specified location, or
run : 

```bash
picom-gui <config-path> <some 5 digit number>
```

## Features

- GTK (YAD) based graphical interface for configuring picom
- Designed specifically for **picom-ftlabs**
- Modular notebook-style UI with separate configuration tabs
- General compositor settings (backend, vsync, damage, logging)
- Shadow configuration (enable/disable, radius, opacity, offsets, color)
- Blur configuration with support for xrender and GL backends
- Fading controls (fade-in, fade-out, delta, ARGB handling)
- Animation controls (stiffness, dampening, clamping, window mass)
- Per-event animation selection (open, unmap, transient windows)
- Window appearance controls (corner radius, opacity, dimming)
- Percentage-based UI values with automatic picom-scale conversion
- Safe and precise config editing using **sedscripts** (old → new replacement)
- No hardcoded paths; configurable target config file
- Supports embedding via YAD plug for integration into larger GUIs
- Does not overwrite config blindly; preserves structure and formatting
- Works with manually built picom forks and custom setups
- Repo-first workflow (no AUR required)

## Command Usage

The `picom-gui` command launches a graphical configuration editor for picom.

### Syntax

picom-gui [CONFIG_FILE] [YAD_PLUG_ID]

### Arguments

CONFIG_FILE
  Optional.
  Path to the picom configuration file to edit.

  Default:
    ~/.config/bspwm/bspwm.d/picom.conf

YAD_PLUG_ID
  Optional.
  Numeric YAD plug identifier used to embed picom-gui
  into an existing YAD notebook window.

  Default:
    23483

### Examples

Launch picom-gui using the default configuration file:

  picom-gui

Edit a custom picom configuration file:

  picom-gui ~/.config/picom/picom.conf

Embed picom-gui into an existing YAD notebook using a custom plug ID:

  picom-gui ~/.config/picom/picom.conf 77777

### Notes

- When used with a YAD plug ID, picom-gui does not create a standalone window.
- All changes are applied by safely modifying existing keys in the config file.
- The command requires picom-ftlabs and sedscripts to be installed beforehand.




