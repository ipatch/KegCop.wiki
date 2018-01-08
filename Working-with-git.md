# Useful nuggets for working with git
To work with git submodules check [this](https://git-scm.com/book/en/v2/Git-Tools-Submodules) out.

To remove a link related to a submodule
```shell
git ls-files --stage | grep 160000
```
will output something similar to,
> 160000 e2b695b0432a600ff6d023ed4c9b9f3516673c7f 0	config/base16-shell
> 160000 911459645f76c7fb977520beddec2d552117e7b2 0	config/config/base16-shell
```shell
git rm --cached config/config/base16-shell
```
---
To test, and make sure you can properly authenticate with a git server such as github.com or bitbucket.org
```fish
ssh -T git@bitbucket.org
ssh -T git@github.com
```