> Note: All the translation files reside inside the [`i18n`](https://github.com/zyrouge/symphony/tree/main/i18n) folder.

## Adding a new language

1. Create a new file inside the `i18n` folder. The file name must be `<locale_code>.yaml`.
2. Use the default language translation ([`i18n/en.yaml`](https://github.com/zyrouge/symphony/tree/main/i18n/en.yaml)) as a base to translate.

## Updating a language file

1. New keys are always and must be added at the end.
2. Add them to the required language file.
3. Check if the summary produces 100% for the respective language.

## Good Practices

- Make sure you indent YAML files properly.
- All the keys are found in [`cli/i18n/keys.json`](https://github.com/zyrouge/symphony/tree/main/cli/i18n/keys.json).
