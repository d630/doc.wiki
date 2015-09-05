```sh
# ~/etc/user-dirs.dirs

XDG_DESKTOP_DIR="$HOME/share/desktop"
XDG_DOWNLOAD_DIR="$HOME/var/tmp/downloads"
XDG_TEMPLATES_DIR="$HOME/share/templates"
XDG_PUBLICSHARE_DIR="$HOME/var/public"
XDG_DOCUMENTS_DIR="$HOME/var/documents"
XDG_MUSIC_DIR="$HOME/var/music"
XDG_PICTURES_DIR="$HOME/var/pictures"
XDG_VIDEOS_DIR="$HOME/var/videos"
```

```sh
# ~/.profile.d/11-evars-user.sh

[ -f "${XDG_CONFIG_HOME}/vars.priv" ] && . "${XDG_CONFIG_HOME}/vars.priv"

X_MAILDIR="${HOME}/var/mail/Maildir"
X_XDG_BACKUPS_DIR="${HOME}/var/backups"
X_XDG_CODE_DIR="${HOME}/var/code"
X_XDG_LIB_DIR="${HOME}/lib"
X_XDG_LOG_HOME="${HOME}/var/log"
X_XDG_MAIL_DIR="${HOME}/var/mail"
X_XDG_SOURCE_DIR="${HOME}/src"
X_XDG_TMP_HOME="${HOME}/var/tmp"

# [...]
```

```
# $ tree  -a -P "*" -n --noreport -L 20 --charset=ascii "$PWD"

/home/user
|-- bin
|-- .cache
|-- .config
|-- etc
|   `-- .git
|-- .local
|-- include
|-- lib
|-- media
|-- share
|   |-- .git
|   |-- Trash
|   |-- applications
|   |-- cert
|   |-- desktop
|   |-- desktop-directories
|   |-- doc
|   |-- fonts
|   |-- icons
|   |-- info
|   |-- mime
|   |-- sounds
|   |-- templates
|   |-- themes
|   `-- recently-used.xbel
|-- src
|-- stow
|   |-- .git
|   |-- .gitignore
|   |-- APP
|   |-- PACKAGE
|   |-- REPO
|   |-- X
|   |   |-- .Xresources
|   |   |-- .xinitrc
|   |   |-- .xserverrc
|   |   |-- .xsession
|   |   |-- .xsessionrc
|   |   |-- bin
|   |   |   `-- .git
|   |   `-- share
|   |       `-- xcolor
|   |-- bash
|   |   |-- .bash_completion.d
|   |   |-- .bash_history
|   |   |-- .bash_logout
|   |   |-- .bash_profile
|   |   |-- .bashrc
|   |   |-- .bashrc.d
|   |   `-- bin
|   |       `-- .git
|   |-- bin
|   |   `-- bin
|   |       `-- .git
|   |-- obin
|   |   `-- bin
|   |       `-- .git
|   |-- openbox
|   |   |-- bin
|   |   |   `-- .git
|   |   |-- etc
|   |   |   `-- openbox
|   |   |       `-- rc.xml
|   |   `-- share
|   |       `-- themes
|   `-- sbin
|       `-- bin
|           `-- .git
`-- var
    |-- backups
    |-- cache
    |-- cloud
    |-- code
    |   |-- archiv
    |   |-- deb
    |   |-- emacs
    |   |-- fritzbox
    |   |-- java
    |   |-- mozilla
    |   |-- projects
    |   |-- vcs
    |   |-- virtualbox
    |   `-- wine
    |-- documents
    |-- lib
    |-- log
    |   `-- .git
    |-- mail
    |-- music
    |-- pictures
    |-- public
    |-- spool
    |-- tmp
    |   `-- downloads
    |-- videos
    `-- virtualization
```