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
1. Set GNOME terminal profile
1. Clone and install dotfiles
    1. `cd ~`
    1. `git clone https://chuahou@github.com/chuahou/dotfiles.git .dotfiles`
    1. `cd .dotfiles`
    1. `./install.sh`
1. Reboot

These tasks can be performed alongside running setup:

1. Login to Firefox and configure:
    1. `layers.acceleration.force_enabled` to `true` in `about:config`
    1. Enable bookmarks bar
    1. Disable playlist autoplay in YouTube enhancer
1. Adjust power options in `gnome-control-center`

Applications requiring manual login/configuration ASAP:

1. eduroam
1. NordVPN
1. Telegram
1. Spotify