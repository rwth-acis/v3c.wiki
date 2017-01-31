This is a guide for how to add a new language and change translation for the main side.
Currently only programmers can do this, since php files need to be edited. It would be possible to create an admin user, that gets the functionality to edit the languages. For this a new page would be necessary that does the following steps automtically.

# Basic functionality
The whole main page can be translated. Every displayed string of the web site therefor has to be added by calling the function:
`getTranslation(string translationKey, string defaultTranslation); `
Example:
`getTranslation("addcourse:add:create", "Create a new course");`
The method will look into a dictonary of the selected language (choosen for example via the dropdown). If the key is known it will give back the translation and otherwise give back the default translation.

# Adding a new language
To add a complete new language you need to create a new file "translations_< languageCode >.php" in your the folder $sourceCode/locale. To find out where your $sourceCode is, please refer to [General Project Setup](General Project Setup). You could also duplicate translations_en.php with your new filename. as <languageCode> you should only use appropriate locales. For information about those locales please refer [http://cldr.unicode.org/](to this page). Examples are "de" or "de_DE".
Enter for every key the specific translation in your new language.
After that edit file `$sourceCode/locale/languages.php`. Add the code and its translation to be shown in the dropdown.
The new language is now available without a restart of the system.

# Edit translations
* Open the file $sourceCode/locale/translations_<languageCode>.php (described above)
* Edit the translation you want to edit.
