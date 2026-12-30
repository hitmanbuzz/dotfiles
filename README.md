# **My Arch Linux Dotfiles**

*My simple arch linux config/dotfiles*

### Enable Muti-Lib (Needed):

-  Enable `mulitlib` in `etc/pacman.conf`

### ⚠️ Reminder:

`Hyprland` is not installed by default.<br>
You need to setup your own `Rice Manager` yaml config because every user can have different packages to install on their Linux system

**Symlinking Program**: *[Symlinker](https://github.com/hitmanbuzz/symlinker) (Made by Me)*<br>
**Rice-Manager Program**: *[Rice Manager](https://github.com/hitmanbuzz/rice-manager) (Made by Me)*

## Full Installation
```
git clone --recurse-submodules https://github.com/hitmanbuzz/dotfiles.git
cd dotfiles
chmod +x ./bin/symlinker-linux-amd64
chmod +x ./bin/rice_manager
./bin/rice_manager ./rice.yaml
```

![Image-1](./screenshots/1.png)
![Image-2](./screenshots/2.png)
![Image-3](./screenshots/3.png)
