To upgrade a yarn package
```fish
yarn upgrade package@version
```
To print the global bin directory where yarn installs packages
```fish
yarn global dir
```
To print globally installed packages
```fish
yarn global list
```
To install a package globally for the $USER
```fish
yarn global add create-react-app --prefix /usr/local
```
> The above command will install `create-react-app` into `/usr/local`<br />

To add a package as a development dependency, see [🙈](https://yarnpkg.com/lang/en/docs/cli/add/)
```fish
yarn add <package> [-D/--dev]
```

## Useful Links
  * [Upgrading a yarn package](https://yarnpkg.com/lang/en/docs/cli/upgrade/)