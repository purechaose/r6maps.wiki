To add a translation, you should first learn how to use git and github. For now, I will assume that you do, but if you need help, send me a DM on discord (`purechaose#1496`) or ask on [the discord](https://discord.gg/aa64S9g).

Now, fork the repository to your own github account, and clone that to your computer. 
# Creating a New Translation File
1. Create a file named `lang-terms.{code}.js` in `dev/js/lang-terms`, where `{code}` is your language's [ISO 639-2 Code](http://www.loc.gov/standards/iso639-2/php/code_list.php)
2. Now, create a skeleton lang-terms file: 
  ```javascript
'use strict';

var R6MLangTermsLanguage = (function(R6LangTerms) {
  var name = 'code',
    terms = {
      mapRooms: {}
    };
  R6MLangTerms.registerLanguage(name, terms);

  return {
    name: name,
    terms: terms
  };
})(R6MLangTerms);
```
  where `Language` in line 3 and `code` in line 4 should be replaced with the name of your language and the ISO code for your language, respectively (e.g. `English` and `en` for English).
3. Add your file to the lists in `dev/utils/lang-csv.html` and `dev/utils/lang-verifier.html` after the first entry.
4. Add the name of your lang-terms object (should be what you replaced `R6MLangTermsLanguage` with) to the lists in `dev/utils/r6-maps.lang-csv.js` (3 lists) and `dev/utils/r6-maps.lang-tsts.js` (also 3 lists), while maintaining the relative order (e.g. if you put your object after spanish in the first list, it should come after spanish in the second and third).
5. Add your language code as a key in the main translation file (`dev/js/lang-terms/lang-terms.js`) in the languages section, mapping to your language, written in your language (e.g. `de: 'Deutsch'`)
5. Follow the steps for editing a translation file:
# Editing a Translation File
6. Open `dev/utils/lang-verifier.html` in your browser.
7. Find the column with your language, and for any key in the leftmost column that you have `not defined`, add the key and the value in your language.
8. Note that no language file is complete, so you don't need to fill everything in - and if you don't the English term will just be used instead.
9. That's it! Thanks for helping maintain this program. Once again, let me know if you have any questions or clarifications.