
# Clone wollok-ts

You must clone [Wollok TS](https://github.com/uqbar-project/wollok-ts) project in a desired folder. **Follow README instructions**.

# Working in wollok-ts project

Replace that repository as `wollok-ts` dependency:

```bash
npm install <PATH-TO-WOLLOK-TS-LOCAL-REPOSITORY>
```

You should see the change reflected in `package.json`:

```json
"dependencies": {
  "wollok-ts": "file:../wollok-ts" // it depends on the folder you installed wollok-ts
},
```

Remember that after any change in Wollok TS project, you must re-build that project locally by running:

```bash
npm run build
```

And re-add it as a dependency:

```bash
npm i
```

Be careful about relative imports in wollok-ts.