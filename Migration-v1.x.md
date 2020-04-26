🎉 **i18n Ally v2.0** is released with the new Editor UI and Review System! 

Thanks for all the support and hope you enjoy this update ;) 

[Detailed Changelog](https://github.com/antfu/i18n-ally/blob/master/CHANGELOG.md#200-2020-04-24)

## Breaking Changes

- Javascript, Typescript, INI, POT locale parsers are now **disabled** by default. You can enable them by `"i18n-ally.enabledParsers": ["js", "ts", "ini"]`
- Config `i18n-ally.promptTranslatingSource` renamed to `i18n-ally.translate.promptSource`
- Config `i18n-ally.keyMatchRegex` renamed to `i18n-ally.regex.key`
- Config `i18n-ally.derivedKeyRules` renamed to `i18n-ally.usage.derivedKeyRules`
- `keyMatchReg` field in custom framework renamed to `usageMatchRegex`

## New Features

<details>
<summary><a href='https://github.com/antfu/i18n-ally/wiki/Editor UI'>Editor UI</a></summary>

![](https://github.com/antfu/i18n-ally/raw/screenshots/editor.png?raw=true)
</details>

<details>
<summary><a href='https://github.com/antfu/i18n-ally/wiki/Review-&-Collaboration-System'>Review & Collaboration System</a></summary>

![](https://github.com/antfu/i18n-ally/raw/screenshots/review-editor.png?raw=true)
</details>

<details>
<summary><a href='https://github.com/antfu/i18n-ally/wiki/Review-&-Collaboration-System#translation-candidates'>Translation Candidates</a></summary>

![](https://github.com/antfu/i18n-ally/raw/screenshots/translation-candidate-editor.png?raw=true)
</details>

<details>
<summary>In place annotations</summary>

![](https://github.com/antfu/i18n-ally/raw/screenshots/annotation-animated.gif?raw=true)

If you would like to use the side annotations in v1.x, config with

```jsonc
"i18n-ally.annotationInPlace": false,
```
</details>


## Notable Changes

- Docs moved to [Wiki](https://github.com/antfu/i18n-ally/wiki)
- Performance improves
- Translation services improve
- New config `i18n-ally.translate.services`
- New config `i18n-ally.languageTagSystem` (default to `bcp47`)
- Update icons to match VS Code's new icon system
- Transloco: support [`read`](https://netbasal.gitbook.io/transloco/translation-in-the-template/structural-directive#utilizing-the-read-input) usage