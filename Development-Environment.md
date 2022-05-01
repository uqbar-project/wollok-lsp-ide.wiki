
# Base development environment

## IDE

[**Visual Studio Code (most recent version)**](https://code.visualstudio.com/) with these extensions

- Auto Import, steoates
- ESLint, Microsoft
- Import Cost, Wix
- Move TS, tnrich

Must confirm which of these extension should we use:

- Jest, Orta
- Jest Runner, firsttris
- Test Explorer UI, Holger Benl

Must confirm if we should add Prettier as a formatter for VSCode:

- (Optional, not needed) Prettier - Code Formatter, Prettier
- Prettier ESLint, Rebecca Vest

Additional extensions recommended:

- Local History, xyz
- GitLens - Git supercharged, Eric Amodio
- Git History, Don Jayamanne
- Git Graph, mhutchie
- TabNine, TabNine

## Node

- [node 15 or newer](https://nodejs.org/es/)
- [nvm - node version manager](https://github.com/nvm-sh/nvm)

Make sure you are using the right version of node by running this command:

```bash
nvm use
```

This should show something like:

```bash
Found '/home/.../wollok-linter/.nvmrc' with version <v15.4.0>
Now using node v15.4.0 (npm v7.0.15)
```

## Project

- Clone this repo locally
- Go to root folder and download dependencies

```bash
npm i
npm run compile # needed before tests
npm t
```

## Running linter locally

Just use the Run menu inside Visual Studio Code:

![wollok-linter](https://user-images.githubusercontent.com/4549002/130336760-84120011-83d8-43b2-beeb-b41833ab9420.gif)

