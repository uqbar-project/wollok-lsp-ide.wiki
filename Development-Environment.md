
## Required skills

- **Typescript**: Intermediate
- **yarn**: Basic - install, run commands
- **Bash / Git Bash**: Basic - run commands

## Base development environment

Take a look at [this page](https://uqbar-project.github.io/wollok-ts/pages/How-To-Contribute/Developer-environment.html) in order to install the required components for developing Wollok.

Additionally, this project uses _yarn_ as it's package manager, here are the [installation instructions](https://yarnpkg.com/getting-started/install)

## Project

- Clone this repo locally
- Go to root folder and download dependencies

```bash
yarn
yarn test
```

## Tests

We have several way to run different kind of tests:

- `yarn test`-> runs all tests (unit & e2e tests)
- `yarn test:e2e` -> runs all e2e tests. It downloads VSC and runs autocompletion, diagnostics, etc. It's slow.
- `yarn test:unit` -> runs only unit tests. Faster but it does not cover all components.

If you want to run the client test, you can either execute `yarn workspace wollok-lsp-client test` or just a `yarn test` in `client` folder.

## Running LSP IDE locally

Inside Visual Studio Code, go to Run menu > Start Debugging (F5), or Run without debugging:

![wollok-lsp-ide](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/8e084d4c-f377-451a-a899-39d5b8a898af)

## We, the People

If you need some human interaction, you're always welcome at [our Discord channel](https://discord.gg/Nv72jnTR). We also have [a list of first good issues](https://github.com/uqbar-project/wollok-lsp-ide/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) you can take a look and ask for help to get more information.

