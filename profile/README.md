# cornucopia

A Wayland desktop made of small pieces: a window manager forked from dwl, a launcher and
configurer, a status bar, and one app for files, text and images. The apps are sc2 programs,
text first, with real images placed on the text grid. Everything reads one config format.

It is not released yet. Some pieces still carry the project's earlier name, fig.

| Repo | What it is |
|---|---|
| [cornucopia](https://github.com/cornucopia-desktop/cornucopia) | the desktop itself: the window manager, the apps and the session glue, in one repo |
| [sc2](https://github.com/cornucopia-desktop/sc2) | the program model the apps use: a program describes its screen in shared memory and a host draws it, the way a terminal runs a TUI; the contract and a small reference host |
| [forms](https://github.com/cornucopia-desktop/forms) | the config format: s-expression forms, where a value can be read from another file and nothing is evaluated; also formjecter, which copies those values into other programs' configs |
| [dinit-void](https://github.com/cornucopia-desktop/dinit-void) | Chimera Linux's dinit ported to Void, for the desktop's live ISO |
