# Screenmons

Download the file for your system. This page has the downloads only.

## Windows

[Screenmons-1.0.0-windows.exe](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-windows.exe)

1. Download the file and run it. It installs Screenmons for the current user and adds a Start menu entry.
2. Start Screenmons from the Start menu.
3. Uninstall from Windows Settings.

## Ubuntu

[Screenmons-1.0.0-ubuntu.zip](https://github.com/souravjitwrotethis/Screenmons-playtest/releases/download/v1.0.0/Screenmons-1.0.0-ubuntu.zip)

1. Download the zip and unzip it.
2. Install the packages the app uses:

```
sudo apt-get install python3-gi gir1.2-gtk-3.0 gir1.2-wnck-3.0 python3-cairo python3-pil
```

3. From the unzipped folder:

```
./screenmons-install
```

4. Start with `screenmons`. Stop with Ctrl+C or `screenmons --stop`.
5. Update with `./screenmons-update`. Remove with `./screenmons-uninstall`.
