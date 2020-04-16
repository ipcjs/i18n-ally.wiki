## Common Configurations

All fields must be prefixed with "`i18n-ally.`" in settings.

| Field | Default | Description |
| --- | --- | --- |
| `sourceLanguage` | `en` | The primary locale for the project. It will also be the source language when translating |
| `displayLanguage` | `en` | Display language in annotations and tree views |
| `localesPaths` | auto | Locales directory path, relative to the root of your project. It can also be an array of paths. Glob patterns are acceptable |
| `keystyle` | auto | Key style in your locale files. Can be `flat`({"a.b.c": "..."}) or `nested`({"a": {"b": {"c": "..."}}}) |
| `annotations` | `true` | Enable inline annotations |
| `keepFulfilled` | `false` | Always keep all keys fulfilled with empty strings |
| `enabledFrameworks` | auto | Specify the supported framework(s) to enable. If no value is set, the extension will detect frameworks automatically |

## Other Configurations

Check out other sections for their related configs.

- [Locale Formats](https://github.com/antfu/i18n-ally/wiki/Locale-Formats)
- [Machine Translation](https://github.com/antfu/i18n-ally/wiki/Machine-Translation)
- [Path Matcher](https://github.com/antfu/i18n-ally/wiki/Path-Matcher)
- [Namespaces](https://github.com/antfu/i18n-ally/wiki/Namespaces)
- [Custom Framework](https://github.com/antfu/i18n-ally/wiki/Custom-Framework)

## Advanced Configurations

| Field | Default | Description |
| --- | --- | --- |
| `keyMatchRegex` | `[\w\d\. \-\[\]]*?` | Regex for keypath matching. Set it to `.*?` to allow Unicode |
| `promptTranslatingSource` | `false` | Prompt to select the source locale on translating every time. If set to false, the source language in the config will be used |
| `disablePathParsing` | `false` | Enable this if you use natural languages as the key of your locale messages |
| `readonly` | `false` | Work on read-only mode. Translating and editing will be disabled |