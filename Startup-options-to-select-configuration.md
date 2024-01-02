## Startup options to configure mpv

### Mpv conf
- Specify configuration file to be parsed after the default ones: `--include= myconfig.conf`
	- can be used to split mpv.conf into multiple files.


### Scripts
- Disable auto-loading scripts from the scripts folder: `--no-load-scripts`
- Manually load scripts: `--scripts=debug.dll;file2.lua;...` 
- Override script parameters: `--script-opts=key1=value1,key2=value2,...`