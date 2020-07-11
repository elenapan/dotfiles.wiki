# Advanced setup

In this article you will find instructions on how to enable and configure various components and nice-to-have's of this config.

These instructions are not included in the README's quick setup since they are not needed when simply trying out the desktop.

## Show dashboard on startup

Add the following line in your `~/.xprofile`. You can create the file if it does not exist.

```
touch /tmp/awesomewm-show-dashboard
```

## PAM authentication through the AwesomeWM login screen

Instead of authenticating with a custom password stored in plain text inside your configuration files, it is possible to use [PAM](https://wiki.archlinux.org/index.php/PAM) in order to do it using your regular user password in a secure way. [lua-pam](https://github.com/RMTT/lua-pam) allows us to use PAM from within AwesomeWM.

You will need to install the `pam` package through your distribution's package manager and then follow the [instructions to build lua-pam](https://github.com/RMTT/lua-pam).
After building it, you can simply copy the resulting `liblua_pam.so` file to your configuration directory, like so:

```shell
cp liblua_pam.so ~/.config/awesome/
```

If you do not want to install it, no worries!
You can set a custom lock screen password in your user preferences (see next section).

The lock screen will automatically determine the authentication method depending on whether `lua-pam` is installed or not.
