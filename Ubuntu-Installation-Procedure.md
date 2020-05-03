This is for my quick reference of steps I take when setting up a new Ubuntu system.

1. Perform partitioning on original system if dual boot
1. Boot live USB and perform installation
1. `sudo apt install git`
1. Clone this repo:
    1. `mkdir Projects && cd Projects`
    1. `git clone https://chuahou@github.com/chuahou/utility.git`
1. Run setup scripts
    1. `cd utility`
    1. `sudo ./setup_sudo.sh`
    1. `./setup_nonsudo.sh`
1. Use GNOME tweaks to change fonts, disable suspend on lid close and set acceleration profile to flat
1. Clone and install dotfiles
    1. `cd ~`
    1. `git clone https://chuahou@github.com/chuahou/dotfiles.git .dotfiles`
    1. `cd .dotfiles`
    1. `./install.sh`
1. Reboot
1. Clone and install ca-huel-la
    1. `cd ~/Projects`
    1. `git clone https://chuahou@github.com/chuahou/ca-huel-la.git`
    1. `cd ca-huel-la`
    1. `./quick_build.sh`
    1. `sudo apt --fix-broken-install`
    1. `rm ../regolith-*.deb`
    1. `regolith-look refresh`
1. Set GNOME terminal profile
1. Manually update badfont (if necessary)
    1. `cd ~/Projects`
    1. `git clone https://chuahou@github.com/chuahou/badfont.git`
    1. `cd badfont`
    1. Use fontforge to generate font
    1. `cp *.ttf ~/.fonts/`
1. Setup ibus and ibus-mozc
    1. Use gnome-control-center to add Japanese (Mozc)
    1. Setup shortcuts in Mozc for Hiragana mode (dammit Mozc)
    1. Logout and login

These tasks can be performed alongside running setup:

1. Login to Firefox and configure:
    1. Enable bookmarks bar
    1. Disable playlist autoplay in YouTube enhancer
1. Adjust power options in gnome-control-center
1. Change keyboard shortcuts (see image)
    1. Disable default screenshot tools and bind `Print` to `flameshot gui`
1. Disable system sounds

![More shortcuts to change](https://i.imgur.com/8StqS9a.png)

Applications requiring manual login/configuration ASAP:

1. eduroam
1. NordVPN
1. Telegram
1. Spotify