To write to / save a file opened in nvim without having proper permissions
```vim
:w !sudo tee %
```
> see [🙈](https://superuser.com/a/785016/148584) for more info.