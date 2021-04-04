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

## Extension Development

You would need to 

[![Video demo of contributing to i18n Ally VSCode extension](https://user-images.githubusercontent.com/1920639/113513485-b034e900-9572-11eb-99df-332a5f5db158.png)](https://youtu.be/VWKALYfUgxU)

Prerequisites:
* VS Code to contribute to the extension development,
* Extensions listed in [the project recommendation](https://github.com/antfu/i18n-ally/blob/master/.vscode/extensions.json).

Development:
1. Install the dependencies with `yarn install`
1. Run "Debug" (it would be automatically preconfigured) -- press `F5` or go to "Run and debug" and click on ▶️ "Start debugging".
1. A new VS Code instance with an extension loaded would start.

After making changes in the extension source code, you will need to click the "Restart" button on the debug panel to update:
![image](https://user-images.githubusercontent.com/1920639/113513743-d0b17300-9573-11eb-8b15-6b5b0053af8e.png)