<h1 align="center">Terreverte Comics</h1>

<p align="center">A random comic panel every 30 minutes on the KDE Plasma 6 desktop.</p>

<p align="center">
  <img alt="KDE Plasma 6" src="https://img.shields.io/badge/KDE_Plasma-6-8f9f5c?style=flat-square&logo=kde&logoColor=white">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-8f9f5c?style=flat-square"></a>
</p>

<p align="center">
  <img src="screenshots/comics.png" width="320" alt="A two-panel comic on the desktop">
</p>

The comic in the picture was drawn for this page; yours come from the internet or from your own folder.

- **Click:** see it big, in the middle of the screen, to read the small text. Click it, click outside or press Esc to close.
- **Your own folder:** right click → Configure → choose a folder. Then it shows only those images, at random, and downloads nothing. Images you add later show up by themselves. Clear the folder to go back to comics from the internet.
- **Button that shows on hover:** another panel. **Double click:** open the original post in the browser.
- The card takes the shape of each image.
- **On hover:** the post title.
- It pauses when a maximized window covers the desktop.

## Where they come from

From public [Lemmy](https://join-lemmy.org) communities, through their API:

- [Peanuts](https://discuss.online/c/peanuts): only the original Charles Schulz strips, which are posted daily with the date as the title
- [Comic Strips](https://lemmy.world/c/comicstrips): only the best voted of the month

This project includes no images; they belong to their authors. People post them: posts marked as adult content are skipped, but there may be innuendo.
When each image is fetched, the server that hosts it sees your IP, the same as when you open it in a browser.

To change the communities or how often it changes, edit the top of `package/contents/ui/main.qml`.

## Usage

    git clone https://github.com/ARVV-source/terreverte-widget-comics
    cd terreverte-widget-comics
    ./install.sh      # install, or update if you changed something
    ./uninstall.sh    # remove it

The interface is in English, with a Spanish translation. To add a language, copy `po/es.po` to `po/<code>.po` and translate it.

To move it or resize it: right-click the desktop → Enter Edit Mode.

## More from Terreverte

Small pieces for a calm KDE desktop. Each one works on its own.

| | |
|---|---|
| [Style](https://github.com/ARVV-source/terreverte-style) | rounded corners and transparency |
| [Top Bar](https://github.com/ARVV-source/terreverte-top-bar) | active app, clock and system monitor |
| [Dock](https://github.com/ARVV-source/terreverte-dock) | a short dock with a wave |
| [Launcher](https://github.com/ARVV-source/terreverte-launcher) | full-screen app menu |
| [Clock](https://github.com/ARVV-source/terreverte-widget-clock) | big clock and date |
| [Music](https://github.com/ARVV-source/terreverte-widget-music) | what is playing |
| [Resources](https://github.com/ARVV-source/terreverte-widget-resources) | CPU, RAM, GPU and disk in rings |
| [Battery](https://github.com/ARVV-source/terreverte-widget-battery) | charge, time and health |
| [Notes](https://github.com/ARVV-source/terreverte-widget-notes) | quick notes |
| [World Loading](https://github.com/ARVV-source/terreverte-world-splash) | login splash with chunks |

License: GPL-3.0-or-later
