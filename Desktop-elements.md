# Elements

Did you press some random key combo and something weird appeared on your screen?
It is probably one of the elements below.

## Window switcher
+ Activate it with <kbd>super+tab</kbd>. It will instantly take you to the previous window in history.
+ Releasing <kbd>super</kbd> will hide it.
+ It is **fully clickable**, and uses the same mousebinds set in  `keys.tasklist_buttons` inside `keys.lua`.
+ While visible, pressing <kbd>tab</kbd> or <kbd>j</kbd> will start cycling through windows in the current tag.
+ Cycle backwards with <kbd>k</kbd>.
+ Close the current window with <kbd>d</kbd> or <kbd>q</kbd>
+ Minimize the current window with <kbd>n</kbd>.
+ Unminimize a client with <kbd>u</kbd>, starting from the top of the list and moving downwards.

## Dashboard
+ Activate it with <kbd>super+F1</kbd>, or by middle clicking anywhere on the desktop.
+ Dismiss with <kbd>escape</kbd>, <kbd>q</kbd> or <kbd>F1</kbd> or `middle click`.
+ You can scroll on the calendar to switch to the previous / next month. Left click to reset.
+ The fortune box requires `fortune-mod`. Clicking it gives you a new fortune cookie :)
+ The brightness bar requires `light`.
+ The bell icon suspends / re-enables notifications on click.
+ The camera icon takes a screenshot instantly on left click and with a 5 second delay on right click. Requires "screenshot.sh" from my repo. Alternatively you can set your own screenshot command.

## Sidebar
+ Can be toggled with <kbd>super+grave</kbd> (<kbd>grave</kbd> is the key under Escape).
+ Can be activated by moving the mouse to the edge of the screen and hidden by moving the mouse out of it (these settings can be easily enabled/disabled in your `user` preferences in rc.lua).
+ By default it is always above windows, and does not grab your keyboard (so you can have it open while doing something else, or just toggle it for a second to check your battery while you are watching something in fullscreen).
+ Most widgets (volume, search, exit, music...) are clickable.
+ Volume and music update only when they need to, as they are subscribed to pulse and mpd events respectively.
+ For the weather widget I modified this [polybar custom script](https://github.com/x70b1/polybar-scripts/tree/master/polybar-scripts/openweathermap-simple). It uses the [openweathermap API](https://openweathermap.org/api).

## Exit screen
+ Activate it with <kbd>super+escape</kbd>, by clicking Exit on the sidebar, or in the right click menu (awesome -> quit)
+ Mouse controls: Click on any icon to execute the command, `right click` or `middle click` anywhere to cancel.
+ Keyboard controls:
  + <kbd>escape</kbd> or <kbd>q</kbd> or <kbd>x</kbd> to cancel
  + <kbd>p</kbd> to poweroff
  + <kbd>r</kbd> to reboot
  + <kbd>s</kbd> to suspend
  + <kbd>e</kbd> to exit (logout)
  + <kbd>l</kbd> to lock with the built-in lock screen
