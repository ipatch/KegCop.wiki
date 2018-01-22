To write to / save a file opened in nvim without having proper permissions
```vim
:w !sudo tee %
```