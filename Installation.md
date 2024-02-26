<p align="center"><br><br>
  <img width="100" src="https://raw.githubusercontent.com/prasanthrangan/hyprdots/main/Source/assets/hyprdots_logo.png">
</p><br>


## Execution

Clone the repo and change the directory to the script path. Then make sure the user has [w]rite and e[x]ecute permission to the clone directory
```
pacman -Sy git
git clone --depth 1 https://github.com/prasanthrangan/hyprdots ~/Hyprdots
cd ~/Hyprdots/Scripts
```

<br>

> [!Caution]
> Do not execute the script with sudo or as root user

<br>

Now the install script can be executed in different modes,

- for default full hyprland installation with all configs
```shell
./install.sh
```

- for full or minimal hyprland installation + your favorite packages (ex. `custom_apps.lst`) 
```shell
./install.sh custom_apps.lst # full install custom_hypr.lst + custom_app.lst with configs
./install.sh -i custom_apps.lst # minimal install custom_hypr.lst + custom_app.lst without configs
```

- each [section](#process) can also be independently executed as,
```shell
./install.sh -i # minimal install hyprland without any configs
./install.sh -d # minimal install hyprland without any configs, but with (--noconfirm) install
./install.sh -r # just restores the config files
./install.sh -s # start and enable system services
./install.sh -drs # same as ./install.sh, but with (--noconfirm) install
```

<br><br>


## Process

The install script has sections : &ensp;[<kbd>1</kbd>](#-Section-1)&ensp;[<kbd>2</kbd>](#-Section-2)&ensp;[<kbd>3</kbd>](#-Section-3)&ensp;[<kbd>4</kbd>](#-Section-4)&ensp;[<kbd>5</kbd>](#-Section-5)&ensp;<br><br>

### *<div align = right>// Section 1</div>*
#### Pre-Install
```shell
./install.sh -ir # this section only runs when [i]nstall and [r]estore options are passed
```

- detect grub
  - backup existing config file `/etc/default/grub` and `/boot/grub/grub.cfg`
  - add `nvidia_drm.modeset=1` to boot option, only for nvidia system
  - install grub theme based on user input,
    - <kbd>1</kbd> for `retroboot`
    - <kbd>2</kbd> for `pochita`
    - <kbd>*</kbd> press any other key to skip grub theme

- detect systemd-boot
  - backup existing config files `/boot/loader/entries/*.conf`
  - add `nvidia_drm.modeset=1` to boot option, only for nvidia system

- configure pacman
  - backup existing config file `/etc/pacman.conf`
  - enable candy and parallel downloads
  - add `xero_hypr` repo (yet to be implemented)

<br>

### *<div align = right>// Section 2</div>*
#### Install
```shell
./install.sh -i
```

- prepare a temp list of packages from main package list [custom_hypr.lst](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/custom_hypr.lst)
- here `custom_hypr.lst` is a `|` delimited control file where column,
  - <kbd>1</kbd> is the package name
  - <kbd>2</kbd> is space separated package list to check cyclic dependency

- if the user pass additional list (for ex. `custom_apps.lst`), then add it to the temp list

- install shell based on user input,
  - <kbd>1</kbd> for `zsh`
  - <kbd>2</kbd> for `fish`

- if nvidia card is detected, add corresponding `nvidia-dkms` and `nvidia-utils` to the temp list based on [lookup](https://github.com/prasanthrangan/hyprdots/tree/main/Scripts/.nvidia)

- install AUR helper based on user input,
  - <kbd>1</kbd> for `yay`
  - <kbd>2</kbd> for `paru`

- install packages from the generated temp list
  - use `pacman` to install package if its available in official arch repo
  - use AUR helper ( detect if its `yay` or `paru` ) to install packages if its available in AUR

<br>

#### Default
```shell
./install.sh -d
```

- exactly same as install, but with `--noconfirm` option
- will skip user input and use default option(s) to install, but prompts sudo password when required

<br>

### *<div align = right>// Section 3</div>*
#### Restore
```shell
./install.sh -r
```

- restore gtk themes, icons, cursors and fonts
  - uncompress `*.tar.gz` files from `Source/arcs/` to the target location based on this [restore_fnt](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/restore_fnt.lst) control file
  - here `restore_fnt.lst` is a `|` delimited control file where column,
    - <kbd>1</kbd> is compressed source `*.tar.gz` file located in `Source/arcs/`
    - <kbd>2</kbd> is the target location to extract

- restore config files
  - restore the dot files based on this [restore_cfg](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/restore_cfg.lst) control file
  - here `restore_cfg.lst` is a `|` delimited control file where column,
    - <kbd>1</kbd> is overwrite flag [`Y`/`N`], to overwrite the target from source if it already exist
    - <kbd>2</kbd> is backup flag [`Y`/`N`], to copy the target file to backup directory
    - <kbd>3</kbd> is the target directory path
    - <kbd>4</kbd> is the source file/directory name(s), space separated list
    - <kbd>5</kbd> is the space separated package dependency list, to skip configs for packages that are not installed

- generate wallpaper cache
- fix/update all the symlinks used

<br>

### *<div align = right>// Section 4</div>*
#### Post-Install
```shell
./install.sh -ir # this section only runs when [i]nstall and [r]estore options are passed
```

- patch/skip additional themes from [themepatcher](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/themepatcher.lst) list, based on user input

- configure sddm
  - install sddm theme based on user input,
    - <kbd>1</kbd> for `candy`
    - <kbd>2</kbd> for `corners`

- set dolphin as default file manager
- configure shell
  - detect shell installed, `zsh` or `fish`
  - for zsh, install plugins based on [restore_zsh](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/restore_zsh.lst) list

<br>

### *<div align = right>// Section 5</div>*
#### Service
```shell
./install.sh -s
```

- enable and start system services based on [system_ctl](https://github.com/prasanthrangan/hyprdots/blob/main/Scripts/system_ctl.lst) list

