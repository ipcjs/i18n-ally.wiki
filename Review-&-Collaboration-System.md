> Available from v2.0

Reviewing is a common feature you could found on many online translation management services. But instead of syncing your code with the services every time, i18n Ally now offers an alternative way to do that -- **Reviewing translations inside VS Code** and **Collaborating** with the source control!

## Review

Reviewing is accessible in the [Editor UI](https://github.com/antfu/i18n-ally/wiki/Editor-UI), Gutters and the side panel. You could use the reviewing system to leave comments and give suggestions.

![](https://github.com/antfu/i18n-ally/blob/screenshots/review-editor.png?raw=true)
![](https://github.com/antfu/i18n-ally/blob/screenshots/review-gutter.png?raw=true)
![](https://github.com/antfu/i18n-ally/blob/screenshots/review-sidebar.png?raw=true)

## Collaboration

The review comments will be stored in `.vscode/i18n-ally-reviews.yml`. We suggest you commit this file into git in order to collaborate with others. In this way, the reviews state is always matched to the translations you have!

By default, your name and email are read from your local git setting. You can change them by

```jsonc
// default: git config user.name
"i18n-ally.review.user.name": "Your Name",

// default: git config user.email
"i18n-ally.review.user.email": "hi@example.com",
```

Avatars are requested from [Gravatar](https://en.gravatar.com/) with your email, which is widely used by many websites/softwares. Set one now if you haven't!

## Translation Candidates

By default, machine translating will directly write the translation to the locale files. But if you would like to have one more layer of controlling machine-translated content, you can enable the Translation Candidates System by

```jsonc
"i18n-ally.translate.saveAsCandidates": true,
```

With the translation candidates, you can review and edit the translation before being wroten to your locale files. 

![](https://github.com/antfu/i18n-ally/blob/screenshots/translation-candidate-editor.png?raw=true)
![](https://github.com/antfu/i18n-ally/blob/screenshots/translation-candidate-sidebar.png?raw=true)