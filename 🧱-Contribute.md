Glad to know you want to contribute! Thanks in advance.

Based on what you are working on, you would need to go with different steps:

### Working on Translations

If you would like to help translate this extension, you can do it by following steps.

1. Fork this repo and clone it to you local machine
2. Copy `package.nls.json` to `package.nls.<locale-code>.json` in the root of the repo
3. Translate every single message in the new JSON file you created.
4. You may also update the table above in README.md.
5. Commit changes and make a PR to this repo

We recommend you to use VSCode with `i18n-ally`. It supports i18n for VSCode extension development which can help you translate itself 😁.

### Working on the Extension

```bash
npm run dev
```

Then press F5 to start the debug editor.

For every time you changed the code, webpack will auto rebuild for you. But to test it out, you need to click the green refresh button in the hover panel of your VS Code to reload.

### Working on the Webview Editor

Besides the step above, you would need to run an additional command in another terminal:

```bash
npm run dev:editor
```

Every time you changed the code of the "Editor", you would need to reopen the "Editor" to update its content.
