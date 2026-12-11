# Screenmons

Screenmons puts pets on your screens. They walk, follow a leader, and fight until one is called back into a Poké Ball. The winner dances, then goes back to wandering. Drag a pet and let go toward another screen to flick it across. Double-click a pet to read its info slip. That pet stays put until you close the slip.

Version 1.0.0. This page is the playtest guide.

## On the screen

| | | | |
| --- | --- | --- | --- |
| ![Charizard](docs/examples/0006-charizard.png) | ![Pikachu](docs/examples/0025-pikachu.png) | ![Jigglypuff](docs/examples/0039-jigglypuff.png) | ![Gengar](docs/examples/0094-gengar.png) |
| Charizard, dex 6 | Pikachu, dex 25 | Jigglypuff, dex 39 | Gengar, dex 94 |
| ![Eevee](docs/examples/0133-eevee.png) | ![Dragonite](docs/examples/0149-dragonite.png) | ![Mewtwo](docs/examples/0150-mewtwo.png) | ![Lucario](docs/examples/0448-lucario.png) |
| Eevee, dex 133 | Dragonite, dex 149 | Mewtwo, dex 150 | Lucario, dex 448 |

## Downloads

The installers are on the playtest release. They are larger than GitHub allows inside the branch, so they are not stored in this tree.

- Windows: [Screenmons-1.0.0-windows.exe](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-windows.exe)
- Ubuntu: [Screenmons-1.0.0-ubuntu.zip](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-ubuntu.zip)

## The window

The window is wide. The left side is the choice for the current step. The right side tells you which step you are on, what to do, and gives you one red button. Dark and Light sit in the top corner. A gray button is one you cannot use yet. Red means it is selected.

![The send step, with fight and shiny selected](docs/examples/launcher-send.png)

| Step | Left side | Red button |
| --- | --- | --- |
| 1. How many | 1, 2, 3, 4, 5, 6, or random | Next |
| 2. Which | One number box per pet, from 1 to the last dex number, and Random beside each box | Next, once every box has a number |
| 3. Send | The subcommands below | Put them on screen |

Run in background appears after the pets are on the screens. Open Screenmons again to show the same window. Closing the window stops the pets unless it is running in the background.

## Subcommands

You can turn on more than one. Click a chosen one again to turn it off. Wander clears the rest and just lets them walk.

These need two pets, so they stay off when the count is 1, and when the count is random, because random can be one: fight, greet, buddy, play.

Some cannot be combined. Home sends them away, so it does not run with sleep, yawn, dizzy, fight, play, interact, pet, sing, greet, or buddy. A nap (sleep or yawn) does not run with fight, play, dizzy, interact, sing, greet, or buddy. A fight does not run with play, dizzy, interact, greet, or buddy. Shiny, mega, and watch can sit on top of the others.

| | Subcommand | What the opening pets do | Example |
| --- | --- | --- | --- |
| ![sleep](docs/examples/sub-sleep.png) | sleep | Start asleep | `screenmons --25 --sleep` |
| ![yawn](docs/examples/sub-yawn.png) | yawn | A short nap | `screenmons --133 --yawn` |
| ![fight](docs/examples/sub-fight.png) | fight | Fight until one faints. Needs two | `screenmons --94,150 --fight` |
| ![interact](docs/examples/sub-interact.png) | interact | Each one strikes once | `screenmons --150 --interact` |
| ![play](docs/examples/sub-play.png) | play | A friendly lunge. Needs two | `screenmons --25,133 --play` |
| ![greet](docs/examples/sub-greet.png) | greet | A new pet walks up to one already there. Needs two | `screenmons --39,25 --greet` |
| ![buddy](docs/examples/sub-buddy.png) | buddy | The first leads. The others follow, including onto the next screen. Needs two | `screenmons --25,133 --buddy` |
| ![pet](docs/examples/sub-pet.png) | pet | Hearts | `screenmons --39 --pet` |
| ![sing](docs/examples/sub-sing.png) | sing | A short song | `screenmons --39 --sing` |
| ![dizzy](docs/examples/sub-dizzy.png) | dizzy | They sit under stars | `screenmons --448 --dizzy` |
| ![watch](docs/examples/sub-watch.png) | watch | They face the pointer | `screenmons --25 --watch` |
| ![home](docs/examples/sub-home.png) | home | They run off | `screenmons --25 --home` |
| ![shiny](docs/examples/sub-shiny.png) | shiny | Shiny colors for the session, when that art exists | `screenmons --6 --shiny` |
| ![mega](docs/examples/sub-mega.png) | mega | Mega form for the session, when that species has one | `screenmons --6 --mega` |

A few together:

```
screenmons --25
screenmons --6 --shiny,mega
screenmons --1,6,150 --buddy,watch
screenmons --39 --pet,sing
screenmons --help
```

Dex numbers come first. Behavior flags come after them, alone or as a comma chain. `--help` is only valid by itself. `--25` is Pikachu, `--6` is Charizard, `--133` is Eevee.

## Interactions

Drag a pet and let go. A small flick makes it hop. A real throw sends it across the screen, and a throw toward the next screen lands on that screen. A very hard throw leaves it dizzy when it lands.

![A flick onto the next screen](docs/examples/act-flick.png)

Double-click a pet. It stays put and the info slip opens. The slip shows the dex number, the name, and the entry. The mark in the corner closes it, and the pet walks again.

![Double-click opens the slip](docs/examples/act-slip.png)

![Pikachu's info slip](docs/examples/info-pikachu.png)

![Charizard's info slip](docs/examples/info-charizard.png)

Right-click a pet that is not held by the slip and it runs off.

![Right-click sends the pet off](docs/examples/act-run.png)

In a fight, a red bar sits above each pet. They keep trading hits until one bar is empty. The loser is pulled back into a Poké Ball by one thick red ray, and its silhouette turns translucent red as the ray hits. The ball swings in from an edge of a screen. The winner dances and keeps the health it has left.

![The recall ray](docs/examples/act-recall.png)

## Windows

1. Download `Screenmons-1.0.0-windows.exe`.
2. Run that file. It places the bundled runtime first, then Screenmons, for the current user in `%LOCALAPPDATA%\Screenmons`, and adds a Start menu entry. Run the same file again to update an install that is already there.
3. Start Screenmons from the Start menu. A window opens, the same three steps as on Ubuntu: how many, which dex numbers, then which subcommands. Dark and Light sit in the top corner. Stop pets and Uninstall are in the window. There is no console.
4. Close the window with its close button. That stops the pets, unless you chose Run in background. Open Screenmons again and the same window comes back.

5. Uninstall from the window, or from Windows Settings. Uninstall stops the pets first.

If Windows SmartScreen warns you, choose More info, then Run anyway. Clicks land on a pet only. Clicks that miss pass through to the windows underneath.

## Ubuntu

Screenmons needs an X11 session.

1. Download `Screenmons-1.0.0-ubuntu.zip` and unzip it.
2. From the unzipped folder, install Screenmons for the current user. The script installs `python3-gi`, GTK, Wnck, cairo, and Pillow first, then the app. It asks for your password for that package step.

```
./screenmons-install
```

This adds the `screenmons` command on `~/.local/bin` and a Screenmons entry in the app menu. `~/.local/bin` needs to be on `PATH`. A second install stops and tells you to update instead.

3. Open Screenmons from the app menu.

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
