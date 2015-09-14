```sh
XDG_DESKTOP_DIR="$HOME/local/share/desktop"
XDG_DOCUMENTS_DIR="$HOME/local/share/documents"
XDG_DOWNLOAD_DIR="$HOME/tmp/downloads"
XDG_MUSIC_DIR="$HOME/local/share/music"
XDG_PICTURES_DIR="$HOME/local/share/pictures"
XDG_PUBLICSHARE_DIR="$HOME/local/var/public"
XDG_TEMPLATES_DIR="$HOME/local/share/templates"
XDG_VIDEOS_DIR="$HOME/local/share/videos"
```

```
# tree  -a -P "*" -n --noreport -L 20 --charset=ascii "$PWD"

/home/user
|-- .config
|-- .local
|-- go
|-- local
|   |-- .config
|   |-- .local
|   |-- bin
|   |-- etc
|   |-- games
|   |-- include
|   |-- lib
|   |-- sbin
|   |-- share
|   |   |-- Trash
|   |   |-- applications
|   |   |-- bash
|   |   |-- cert
|   |   |-- documents
|   |   |-- desktop
|   |   |-- fonts
|   |   |-- icons
|   |   |-- keyrings
|   |   |-- music
|   |   |-- pictures
|   |   |-- sounds
|   |   |-- templates
|   |   |-- videos
|   |   |-- themes
|   |   |-- wallpapers
|   |   `-- zsh
|   |-- src
|   |-- stow
|   |   `-- xstow.ini
|   |-- stow-pub
|   |   |-- .git
|   |   |-- bin
|   |   |   `-- .git
|   |   `-- xstow.ini
|   `-- var
|       |-- backups
|       |-- cache
|       |-- lib
|       |-- log
|       |-- mail
|       |   |-- queue
|       |   `-- storage
|       |-- public
|       |-- spool
|       `-- tmp
|-- npm
|-- perl5
|-- pkg
|   `-- xstow.ini
|-- src
`-- tmp
    `-- downloads
```
