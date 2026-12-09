---
name: restore-i3-dmenu
description: Restore functionality of the i3 application launcher by creating symbolic links and installing required dependencies like xwayland-tools. Use when Alt+D fails to open dmenu despite being correctly defined in the configuration file.
---

# Restore i3 Application Launcher Shortcut

## Problem
The keyboard shortcut `Alt+D` fails to open the application launcher (`dmenu`). When pressed, no menu appears on the screen despite being correctly defined in the i3 configuration file.

## Root Cause
1. **Missing Symbolic Link:** The i3 configuration expects an executable named `/usr/bin/dmenu_run`. In this environment, while a wrapper exists at `/usr/bin/i3-dmenu-desktop`, there is no link connecting these two names.
2. **Missing Dependency:** Even if linked, the base utility `dmenu` (provided by the `suckless-tools` package) was not installed in the container's filesystem, causing the launcher script to fail silently.

## Resolution Steps
To restore functionality:

1. **Create the symbolic link:**
   Ensure that the system recognizes the command used in the config file by linking it to the available desktop tool:
   ```bash
   sudo ln -sf /usr/bin/i3-dmenu-desktop /usr/bin/dmenu_run
   ```

2. **Install required dependencies:**
   Update and install the base tools needed for dmenu operation:
   ```bash
   sudo apt-get update && sudo apt-get install -y suckless-tools
   ```

## Verification
Press `Alt+D`. A menu should appear at the top of the screen, allowing you to search for applications like a browser or terminal.cat: vim: No such file or directory
