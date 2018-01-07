To display the know <kbd>tab</kbd> completions for a command within fish shell.
```shell
fish_update_completions
```
then to display a list of completions for a command, ie.<br />
```shell
<command> -
```
> the <kbd>tab</kbd> key must be pressed after inserting the <kbd>-</kbd> to display a list of completions.

<details>
<summary>Screenshot 📸 <a href="http://fishshell.com/assets/img/screenshots/man_completions.png">💳</a></summary>
<img src="https://github.com/ipatch/dotfiles/blob/master/lib/fish-tab-completions.png" alt="fish-shell-command-completions">
</details>
<br />

---

To display a list of PATHs on the system
```shell
pretty-path
```
To erase a path from the outputted list
```
set -e PATH[<the_number_of_the_path_entry_to_delete>]
```
Example
```
set -e PATH[3]
```
Credit [💳](https://github.com/fish-shell/fish-shell/issues/2639#issuecomment-301896209)

---

To print a list of aliases for the current fish session
```fish
alias
```
To remove an alias [💳](https://stackoverflow.com/a/22538401/708807)
```fish
functions -e <name_of_alias>
```
Example,
```fish
functions -e less
```