
# Base development environment

## IDE

[**Visual Studio Code (most recent version)**](https://code.visualstudio.com/) with these extensions

- Auto Import, steoates
- ESLint, Microsoft
- Import Cost, Wix
- Move TS, tnrich

Must confirm if we should add Prettier as a formatter for VSCode:

- (Optional, not needed) Prettier - Code Formatter, Prettier
- Prettier ESLint, Rebecca Vest

Additional recommended extensions:

- GitLens - Git supercharged, Eric Amodio
- Git History, Don Jayamanne
- Git Graph, mhutchie

## Node

- [node](https://nodejs.org/)
- [nvm - node version manager](https://github.com/nvm-sh/nvm)

Make sure you are using the right version of node by running this command:

```bash
nvm use

# and if you need to install a specific version
nvm ls
nvm install xxxxx # xxxxx is a node version, like lts-hydrogen
```

This should show something like:

```bash
Found '/home/.../wollok-linter/.nvmrc' with version <vXX.YY.ZZ>
Now using node vXX.YY.ZZ
```

## Project

- Clone this repo locally
- Go to root folder and download dependencies

```bash
npm install
npm run compile # needed before tests
npm test
```

## Running LSP IDE locally

Inside Visual Studio Code, go to Run menu > Start Debugging (F5), or Run without debugging:

![wollok-lsp-ide](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/8e084d4c-f377-451a-a899-39d5b8a898af)


