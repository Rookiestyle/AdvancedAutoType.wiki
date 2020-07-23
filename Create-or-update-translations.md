# Create translation
* Download *AlternateAutoType.template.language.xml*
* Save as AlternateAutoType.\<language identifier\>.language.xml - example: AlternateAutoType.de.language.xml
* Translate relevant texts (optional: Remove texts that don't require translation)
* Change value of *TranslationVersion* to 1: `<TranslationVersion>1</TranslationVersion>`
* Add a line to *version.info* `AlternateAutoType!<language identifier>:1` - example: `AlternateAutoType!de:1`
* Create a pull request

# Update translation
* Download existing translation file
* Update relevant texts
* Increase value of *TranslationVersion* by 1 - example: `<TranslationVersion>1</TranslationVersion>` -> `<TranslationVersion>2</TranslationVersion>`
* Update *version.info* by increasing the translation file's version - example: `AlternateAutoType!de:1` -> `AlternateAutoType!de:2`
* Create a pull request

Users of my [EarlyUpdateCheck](https://github.com/rookiestyle/earlyupdatecheck) plugin will benefit from updating the version.info file as they will then be notified of a new/updated translation.