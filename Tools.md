# Welcome!

Welcome to the tour of the Wollok LSP IDE's features.


## Execute Wollok

You can execute Wollok code using [Wollok-CLI](https://github.com/uqbar-project/wollok-ts-cli/releases/latest).

### Play with objects in the REPL

Before anything, maybe you want to play with some objects.

Commands are available from the editor with the shortcut `Ctrl + Shift + P` o from the menu `View -> Commands Palette..`.
You can search by `Wollok`:

<img width="975" alt="image" src="https://user-images.githubusercontent.com/4098184/204099843-8c81c40a-c9fc-4f46-b3ba-b00c5dab78ec.png">


You can open a **Wollok terminal** (or [REPL](https://es.wikipedia.org/wiki/REPL)) and evaluate expressions in a session.


https://user-images.githubusercontent.com/4098184/226200946-20c11dc0-8ac1-40ee-baec-38048b4b5e99.mp4



For more information see https://github.com/uqbar-project/wollok-ts-cli.


### Running Wollok tests

You can run Wollok tests from the Editor.

#### Single tests

https://user-images.githubusercontent.com/4098184/226199882-8979f74c-4c33-4edf-96dc-cbbdea5079f0.mov

#### Describes

https://user-images.githubusercontent.com/4098184/226200606-cc3e438b-3751-4f90-a65a-ef7ff6033edf.mov

#### File

https://user-images.githubusercontent.com/4098184/226200173-8e8890a0-8b67-422d-ba75-7396e5d621b7.mov


#### All tests in the project

https://user-images.githubusercontent.com/4098184/226200188-b88b5a56-a190-4854-b684-026cc65e2180.mov

### Running Wollok programs

Analogous to tests, you can run Wollok programs, including Wollok Game 🕹️.


https://user-images.githubusercontent.com/4098184/226204182-20441736-4873-4d19-b90c-7f901fe6f0ed.mp4

# IDE

## Validations

All validations are visible in the text editor and the `Problems` panel.

![image](https://user-images.githubusercontent.com/4098184/226191755-fe48abb9-6bbd-49dd-b939-ae4c93ec5fbc.png)


## Navigation

### Ways of navigating code
- Document symbols, which can be navigated by
  - Triggering the document symbol search (`Ctrl+Shift+O`)
  - Navigating the document outline `Ctrol+Shift+P` + 'View: Focus on Outline view'. More on outline view [here](https://code.visualstudio.com/docs/getstarted/userinterface#_outline-view)
![image](https://user-images.githubusercontent.com/18614957/226203330-4b622bf6-d8c8-4cd4-8127-21313ee43590.png)

  - Navigating the symbol tree
- Workspace symbols (triggered by `Ctrl+T`)
- Go to definition: `Ctrl+Click` on any symbol will take you to its definition or list all the places where it was defined

### Overview
https://user-images.githubusercontent.com/18614957/226201053-60a4a336-c615-4de2-91d0-3118705b28f6.mp4

## Dynamic Diagram


https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/55601f18-4d00-4f66-87dc-b7a7379083c8

Every time you start a REPL session it will activate the Dynamic Diagram: it will show objects references.

- Built-in objects (strings, numbers, dates, in general: library definitions) appear in one color, and there's another color for custom definitions (the one that you code)
- Root references have a thicker line (eg: `seed` and `pepita`) 

### Pin objects

Objects can be
1. pinned: layout is not fully recreated, so its faster but you have to manually locate them
2. or free: objects are relocated when a change is made to best fit the screen

https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/af8201cc-e4db-419b-8eb7-37d9e079dae9

### Further configurations

You can configure dynamic diagram options in Settings:

- opening light mode/dark mode by default
- whether dynamic diagram should be activated when starting a REPL session
- and whether dynamic diagram should open in an external browser or inside Wollok LSP IDE (the default choice).

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/0ace914d-8f41-4f5f-8e9b-f421f32a82b9)


## Autocomplete

Using the shortcut `Ctrl + Space` on the Editor you can access some auto-completion options. Once you select an autocomplete option, you can move using Tab key and complete every placeholder.

https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/0b9918c5-ef0d-445a-806e-806505162d32

It also works for message autocompletion when you write a `.` character:

https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/0ad645b5-569a-4b3b-9427-2c2e359d1843

Autocomplete tools works for describe, tests, object, classes, imports, class initializers, etc. Try it!


# TODO

List what we want but do not have yet. 🏃 

We accept Pull Requests! :octocat: 

- Develop Quick fixes & Refactors
- Develop a [Debugger](https://code.visualstudio.com/api/extension-guides/debugger-extension)

And less priority:

- Develop a Static Diagram view
- Integrate VSCode [Test Runner Tool](https://code.visualstudio.com/api/extension-guides/testing)
- Enhance validation messages: data interpolation, a better explanation of what's going on and how can you solve it, etc.
- Enhance autocomplete tool (connect with the type system and WollokDOC)
- Develop a [Snippet extension](https://code.visualstudio.com/api/language-extensions/snippet-guide)

## Work in progress (WIP)

- Develop a [new highlighter based on AST](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide)
- Develop a [Type system](https://github.com/uqbar-project/wollok-ts/tree/type-system)
- Develop a [Rename refactor](https://github.com/uqbar-project/wollok-lsp-ide/pull/127)
- Develop a [Formatter](https://github.com/uqbar-project/wollok-lsp-ide/pull/117) (based on AST) 

