Glad to know you want to contribute! Thanks in advance.

## Help Translating

If you would like to help translate this extension, you can do it by following steps.

> We recommend you to use VSCode with `i18n-ally`. It supports i18n for VSCode extension development which can help you translate itself 😁.

1. Fork and clone this repo.
2. Create new file `<locale-code>.json` under `./locales` directory.
3. Translate messages in the new JSON file you created. (You may utilize the `i18n Ally: Fulfill keys with empty strings` command)
4. You may also add your name to the [translation contributors table](https://github.com/antfu/i18n-ally#-help-translate-this-extension).
5. Commit changes and make a PR

Much appreciated! 谢谢你!

## Extension Developemnt

You would need to VS Code to run the development builds.

Please make sure you have installed extensions listed in [the project recommendation](https://github.com/antfu/i18n-ally/blob/master/.vscode/extensions.json).

Before you go, install the dependencies by

```bash
yarn install
```

Then press `F5` to start the debug editor.

After doing some changes, you will need to click the green refresh button on the debug panel to update.