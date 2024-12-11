1. Follow the [configuration setup guide](https://github.com/elenapan/dotfiles#setup).

2. Set the AwesomeWM theme.

   You will need to edit `rc.lua` in order to switch the theme to `lovelace`, which is the code name for the 'Mechanical Love' theme.

   At the top of the file you can choose the themes of various components.
   Make sure everything is set to `lovelace`, if the choice exists.
   Finally, set the icon theme to `linebit`.

3. Set the wallpaper to [this](https://i.imgur.com/OsfFKJ0.jpg)

```shell
feh --bg-fill /path/to/keyboards-wallpaper
```

4. Set the colorscheme to [this](https://github.com/elenapan/dotfiles/blob/master/config/colorschemes/lovelace)

```shell
xrdb -merge /path/to/lovelace-colorscheme
```

5. Restart AwesomeWM

   <kbd>super+shift+r</kbd>

Done 💜
