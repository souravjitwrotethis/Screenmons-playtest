# Screenmons

Screenmons puts pets on your screens. They walk, follow a leader, and fight until one is called back into a Poké Ball. The winner dances, then goes back to wandering. Double-click a pet to read its info slip. That pet stays put until you close the slip.

Version 1.1.0. Development and the build pipeline stay in this private repository. Playtesters are invited separately to the private repository Screenmons-playtest. That invitation does not include this source tree.

## Downloads

- Windows: [Screenmons-1.0.0-windows.exe](https://github.com/souravjitwrotethis/Screenmons/releases/download/v1.0.0/Screenmons-1.0.0-windows.exe)
- Ubuntu: [Screenmons-1.0.0-ubuntu.zip](https://github.com/souravjitwrotethis/Screenmons/releases/download/v1.0.0/Screenmons-1.0.0-ubuntu.zip)

## Windows

1. Download `Screenmons-1.0.0-windows.exe`.
2. Run that file. It installs Screenmons for the current user in `%LOCALAPPDATA%\Screenmons` and adds a Start menu entry. Run the same file again to update an install that is already there.
3. Start Screenmons from the Start menu. A window opens with a dex box, a Spawn button, and a button for each command: fight, sleep, interact, mega, shiny, pet, dizzy, home, greet, watch, buddy, yawn, sing, and play. Run in background hides that window and leaves the pets on screen. Open Screenmons from the Start menu to show the window again.
4. Close it with Ctrl+C in that console, or from another terminal:

```
"%LOCALAPPDATA%\Screenmons\Screenmons.App.exe" --stop
```

5. Uninstall from Windows Settings. Uninstall stops the pets first.

Clicks land on a pet only. Clicks that miss pass through to the windows underneath.

## Ubuntu

Screenmons needs an X11 session.

1. Download `Screenmons-1.0.0-ubuntu.zip` and unzip it.
2. Install the packages the app uses:

```
sudo apt-get install python3-gi gir1.2-gtk-3.0 gir1.2-wnck-3.0 python3-cairo python3-pil
```

3. From the unzipped folder, install Screenmons for the current user:

```
./screenmons-install
```

This adds the `screenmons` command on `~/.local/bin` and a Screenmons entry in the app menu. `~/.local/bin` needs to be on `PATH`. A second install stops and tells you to update instead.

4. Open Screenmons from the app menu. The window has a dex box, Spawn, and a button for each command. Run in background hides the window and leaves the pets on screen. The icon is the Screenmons picture, not a gear.

5. Stop it with Ctrl+C in that terminal, or:

```
screenmons --stop
```

6. Update from a newer unzipped copy. The new copy is checked before it replaces the old one:

```
./screenmons-update
```

7. Remove the command, the menu entry, and the installed files. This does not remove the apt packages:

```
./screenmons-uninstall
```

Dex numbers come first. Behavior flags come after them, alone or as a comma chain. `--help` is only valid by itself.

```
screenmons --25
screenmons --1 --sleep
screenmons --6 --shiny,mega
screenmons --1,6,150 --buddy
screenmons --help
```

`--buddy` makes the first pet the leader. The others follow, including across screens. `--fight` starts a fight. `--shiny` and `--mega` hold for the whole session when that species has the art.
