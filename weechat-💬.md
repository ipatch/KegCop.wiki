To toggle the buffer list, ie. the list of channels within weechat.
```shell
/bar toggle buflist
```
>useful for when trying to read a description of a plugin for weechat.

To get weechat notification center support on macOS the below weechat script helps.
[weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)
> weechat will need to be built with python support.
If installing weechat via homebrew make sure to enable python 🐍 support
```shell
brew reinstall weechat --with-python
```