# Screenmons

Screenmons puts pets on your screens. They walk, follow a leader, and fight until one is called back into a Poké Ball. The winner dances, then goes back to wandering. Double-click a pet to read its info slip. That pet stays put until you close the slip.

Version 1.1.0. This page is the playtest guide.

## Downloads

- Windows: [Screenmons-1.0.0-windows.exe](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-windows.exe)
- Ubuntu: [Screenmons-1.0.0-ubuntu.zip](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-ubuntu.zip)

## Windows

1. Download `Screenmons-1.0.0-windows.exe`.
2. Run that file. It places the bundled runtime first, then Screenmons, for the current user in `%LOCALAPPDATA%\Screenmons`, and adds a Start menu entry. Run the same file again to update an install that is already there.
3. Start Screenmons from the Start menu. The window is wide. It walks three steps: how many, which dex numbers, then which subcommands. You can turn on more than one. A choice that needs two pets stays off when you only asked for one. Dark and Light sit in the top corner. Run in background appears after they are on the screens. Open Screenmons again to show the same window. Closing the window stops the pets unless it is running in the background.
4. Close it with Ctrl+C in that console, or from another terminal:

```
"%LOCALAPPDATA%\Screenmons\Screenmons.App.exe" --stop
```

5. Uninstall from Windows Settings. Uninstall stops the pets first.

Clicks land on a pet only. Clicks that miss pass through to the windows underneath.

## Ubuntu

Screenmons needs an X11 session.

1. Download `Screenmons-1.0.0-ubuntu.zip` and unzip it.
2. From the unzipped folder, install Screenmons for the current user. The script installs `python3-gi`, GTK, Wnck, cairo, and Pillow first, then the app. It asks for your password for that package step.

```
./screenmons-install
```

This adds the `screenmons` command on `~/.local/bin` and a Screenmons entry in the app menu. `~/.local/bin` needs to be on `PATH`. A second install stops and tells you to update instead.

3. Open Screenmons from the app menu. The window is wide. It walks three steps: how many, which dex numbers, then which subcommands. You can turn on more than one. A choice that needs two pets stays off when you only asked for one. Dark and Light sit in the top corner. Run in background appears after they are on the screens. Open Screenmons again to show the same window. Closing the window stops the pets unless it is running in the background.

4. Stop it with Ctrl+C in that terminal, or:

```
screenmons --stop
```

5. Update from a newer unzipped copy. The script installs any missing packages first. The new copy is checked before it replaces the old one:

```
./screenmons-update
```

6. Remove the command, the menu entry, and the installed files. This does not remove the apt packages:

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
