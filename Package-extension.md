All information is available in VSCode documentation: https://code.visualstudio.com/api/working-with-extensions/publishing-extension

For both, package and publish, you will need `vsce`:

```bash
npm install -g vsce
```

## Package

To generate a package with the current version of the project, you have to run the next command on project root folder:

```bash
vsce package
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

TODO