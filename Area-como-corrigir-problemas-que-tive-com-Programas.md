Area de comandos uteis para resolver problemas que ja tive com programas:

[(Angular) Watchpack Error (watcher): Error: ENOSPC: System limit for number of file watchers reached]
`sudo sysctl -w fs.inotify.max_user_watches=524288`