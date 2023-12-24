# Mpv portable_config for shaders and custom OSD 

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
- options can also be set in configuration file mpv.conf.
- options set at the mpv command line (mpv.com is used in windows) have higher priority.
- mpv --version (ex: v0.37.0-85-g566a96f2, mpv github commit 566a96f)
- mpv --list-options : lists all program options with type, data range / choices and default values. 
- mpv --scale=help   : lists available values for scale option.

### Most options can be changed at runtime via R/W properties, ex: via keybindings. 
- https://mpv.io/manual/master/#properties, mpv --list-properties
- Some properties are read-only.
- Property values can be displayed on screen or used by scripts.

### Commands: mpv --input-cmdlist
- directly usable in input.conf, can also be called via scripts.

## Key bindings (in portable_config\input.conf)
- KEY command1; command2 #comment
- default keybindings (built-in input.conf): https://github.com/mpv-player/mpv/blob/master/etc/input.conf
- list default keybindings: mpv --idle --script-opts=stats-bindlist=200
- old chart: ![mpbindings.png](https://github.com/mpv-player/random-stuff/blob/master/key_bindings_chart/mpbindings.png)
- built-in script stats.lua OSD, page 4: lists current keybindings.

### Keys
- list/name supported keys: mpv --input-keylist
- test input keys (by pressing them). Lists built-in and current keybindings: display mpv --input-test --force-window --idle

## mpv configuration file (portable_config\mpv.conf) 
- documented example: https://github.com/mpv-player/mpv/blob/master/etc/mpv.conf

### [Profiles] can be defined in mpv.conf
- [Default] profile runs by default.
- built-in profiles: https://github.com/mpv-player/mpv/blob/master/etc/builtin.conf