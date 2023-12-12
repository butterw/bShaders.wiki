# Mpv portable_config for shaders, custom OSD. 
## mpv-dev: https://github.com/mpv-player/mpv
- release notes: https://github.com/mpv-player/mpv/releases
- https://github.com/mpv-player/mpv/blob/master/DOCS/interface-changes.rst
- https://mpv.io/manual/master/

## windows64 builds (shinchiro) 
ex: mpv-x86_64-v3-20231211-git-566a96f.7z (v3 requires avx2)
update with updater.bat: change to weekly or daily in settings.xml 
- https://github.com/shinchiro/mpv-winbuild-cmake/releases (daily)
- https://sourceforge.net/projects/mpv-player-windows/files/64bit/ (weekly)
- releases: https://sourceforge.net/projects/mpv-player-windows/files/release/

## Program Options & Properties
- mpv command line (mpv.com is used in windows) options. They can also be set in configuration file mpv.conf.
- mpv --version (ex: v0.37.0-85-g566a96f2: mpv-dev commit 566a96f)
- mpv --list-options: Lists all program options with type, data range / choices and default values. 
- mpv --scale=help : lists available values for scale option.

### Most options can be changed at runtime via R/W properties, ex: via keybindings. 
- https://mpv.io/manual/master/#properties, mpv --list-properties

## Key bindings (portable_config\input.conf)
- default keybindings (built-in input.conf): https://github.com/mpv-player/mpv/blob/master/etc/input.conf
- list default keybindings: mpv --idle --script-opts=stats-bindlist=200
- old chart: ![mpbindings.png](https://github.com/mpv-player/random-stuff/blob/master/key_bindings_chart/mpbindings.png)
- list/name supported keys: mpv --input-keylist
- test input keys (by pressing them). Lists built-in and current keybindings: display mpv --input-test --force-window --idle
- built-in script stats.lua OSD, page 4: lists current keybindings.

### Commands (usable in input.conf): mpv --input-cmdlist 

## mpv configuration file (portable_config\mpv.conf) + [Profiles]
- documented example: https://github.com/mpv-player/mpv/blob/master/etc/mpv.conf
- built-in profiles:https://github.com/mpv-player/mpv/blob/master/etc/builtin.conf