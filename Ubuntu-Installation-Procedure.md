This is for my quick reference of steps I take when setting up a new Ubuntu system.

1. Perform partitioning on original system if dual boot
	1. [Disable RST](https://discourse.ubuntu.com/t/ubuntu-installation-on-computers-with-intel-r-rst-enabled/15347) if necessary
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
	1. `cd ~/Projects`
	1. `git clone https://chuahou@github.com/chuahou/dotfiles.git dotfiles`
	1. `cd dotfiles`
	1. `./install.sh`
1. Clone knowledge repo
	1. `cd ~/Projects`
	1. `git clone https://chuahou@github.com/chuahou/knowledge.git knowledge`
	1. `cd knowledge`
	1. `git submodule update --init --recursive`
1. Reboot
1. Set default terminal
	1. `sudo update-alternatives --config x-terminal-emulator`
1. Setup ibus and ibus-mozc
	1. Use gnome-control-center to add Japanese (Mozc)
	1. Setup shortcuts in Mozc for Hiragana mode (dammit Mozc)
	1. Logout and login
1. Make default editor neovim
	1. `sudo update-alternatives --config editor`
1. Update [GRUB theme](https://github.com/mateosss/matter)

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
1. NordVPN (+Lynx)
1. Telegram
1. Spotify