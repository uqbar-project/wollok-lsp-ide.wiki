All information is available in VSCode documentation: https://code.visualstudio.com/api/working-with-extensions/publishing-extension

## Package - for local testing

To generate a package with the current version of the project, you have to run the next command on project root folder:

```bash
yarn package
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

### Pre-requisites

- You need to check the new version number in `package.json`
- You need to add changes for the new version in `CHANGELOG.md`
- Emojis are useful to give a quick insight on what's accomplished: you can use VSCode extension :emoji: or https://emojidb.org/coverage-emojis

### Create new release in Github

- Go to [releases page in Github](https://github.com/uqbar-project/wollok-lsp-ide/releases) for this repository.
- Select the `Draft` release and edit it

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/4dd326b2-8184-4c03-b78a-1760aa006700)

Configure it:

- Edit the custom tag, name it `vX.Y.Z` where X.Y.Z represent major.minor.patch part of the version. For example: `0.1.0` > Create tag on publish
- Name the release X.Y.Z (same convention as before)

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/9f916103-88ce-4b05-95ce-3599687c3f61)

- In the description, you should put 1. Wollok TS version and udpate/sanitize the 2. Change log
- Keep `Set as a pre-release` unchecked
- Keep `Set as the latest release` checked
- Once you finished, click on the `Update release` button

### Deploying to Marketplace

In your local environment, open a new Terminal (Git Bash/Bash/zsh) and run:

```bash
./scripts/publish.sh x.y.z
```

where x.y.z must match the current version.

It will

- check for existing x.y.z version in releases tag
- check that `package.json` version should match the version you want to publish
- and check the version is in the `CHANGELOG.md` file
- you must enter the Personal Access Token (PAT) in Azure.

> If you need to bypass any of these validations, edit `publish.sh` but bear in mind they avoid common mistakes we do while publishing releases.

Make sure you have an Azure account on behalf of Uqbar publisher. As a pre-requisite, you must have a token (if you don´t remember it, you can regenerate it). You may need a previous `vsce login uqbar` command (if `vsce` is not recognized you can install it via `yarn install` in the root folder, you'll be asked for the PAT).

### Personal Access Token generation

If you enter [Azure DevOps page](https://dev.azure.com/uqbar/_usersSettings/tokens) you can regenerate the Personal Access Token for Uqbar. Once you generate the token, copy and save it safely because you will no longer able to see it.

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/5579ca1a-e939-4839-84a9-0569bb4b9260)


### Manually create first upload

Download VSIX file from the releases page. Go to [this URL](https://marketplace.visualstudio.com/manage/publishers/uqbar) (if you don't have access, ask [dodain](fernando.dodino@gmail.com) or [elRasta](nahuel.palumbo@gmail.com)). For the first time, 

- you should click on `New extension`
- select Visual Studio Code
- attach VSIX file
- click on Upload

![publishNewExtensionMarketplace](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/457f9df6-a09f-400a-8481-359076bf3a04)

### Manually install a new version

If you want to publish a new version of an existing extension, 

- click on `...` at the right of the extension opening a contextual menu
- then click on `Update`,
- attach VSIX file
- click on Upload

![publishingMarketplace3](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/c702f7b4-63be-4af7-a445-90d634685847)

### Deploying to Open VSX

We also deploy our .vsix file in https://open-vsx.org/extension/uqbar/wollok-lsp-ide

In order to update the file, you can go to `uqbar` namespace in open-vsx. Follow instructions in [this page](https://github.com/EclipseFdn/open-vsx.org/wiki/Publishing-Extensions).