When installing a specific version of ruby ie, 2.3.6 make sure to run the below command
```fish
asdf reshim ruby
```
After the above command is run, the shell environment should find specific gems related to that version of Ruby.
```fish
which rails
```
should output,
> /$HOME/$USER/.asdf/shims/rails