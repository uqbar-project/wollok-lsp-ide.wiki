All information is available in VSCode documentation: https://code.visualstudio.com/api/working-with-extensions/publishing-extension

## Upgrade version in package.json

Go to `package.json` file and change the version:

```json
{
  "name": "wollok-ts-cli",
  "version": "0.0.5",
```

Remember to follow [semantic versioning](https://semver.org/). Then **push it to master branch**.

## Package

To generate a package with the current version of the project, you have to run the next command on project root folder:

```bash
npm run package
```

This will generate a `wollok-lsp-ide-x.y.z.vsix` file on the same folder.

Then you can load the extension in any VSCode from that file:

- Go to _Extensions_ tab
- Press settings button
- "Install from VSIX..."
- Search generated file and _voilà_
<img width="620" alt="image" src="https://user-images.githubusercontent.com/4098184/193472311-379466b9-1e29-409c-8ddc-ceda07996d35.png">

Wollok LSP should be running in your VSCode, open a Wollok file and test it!

## Deploy

### Create new release in Github

- Go to [releases page in Github](https://github.com/uqbar-project/wollok-lsp-ide/releases) for this repository.
- Select the `Draft` release and edit it

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/4dd326b2-8184-4c03-b78a-1760aa006700)

Configure it:

- Target: `master`
- Create a custom tag, name it `vX.Y.Z` where X.Y.Z represent major.minor.patch part of the version. For example: `0.1.0` > Create tag on publish
- Name the release X.Y.Z (same convention as before)

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/f5e1df8e-0320-4247-83d2-7e2ed1db805c)

- In the description, you should put 1. Wollok TS version and udpate/sanitize the 2. Change log

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/a26d0030-b7b5-4b43-9546-efd4a73a2e58)

- Keep `Set as a pre-release` unchecked
- Keep `Set as the latest release` checked

### Deploying to Marketplace

In your local environment, open a new Terminal (Git Bash/Bash/zsh) and run:

```bash
./script/publish.sh x.y.z
```

where x.y.z must match the current version.

Make sure you have an Azure account on behalf of Uqbar publisher. As a pre-requisite, you must have a token (if you don´t remember it, you can regenerate it). You may need a previous `vsce login` command (if `vsce` is not recognized you can install it via `npm i -g vsce`).

### Manual upload

Download VSIX file from the releases page. Go to [this URL](https://marketplace.visualstudio.com/manage/publishers/uqbar) (if you don't have access, ask [dodain](fernando.dodino@gmail.com) or [elRasta](nahuel.palumbo@gmail.com)):

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/3314f616-f067-4064-bde5-8b6eeff6bc97)

- select Visual Studio Code
- attach VSIX file
- click on Upload

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/668c21c5-01c8-4a37-a40d-8de3dabd4e5a)
