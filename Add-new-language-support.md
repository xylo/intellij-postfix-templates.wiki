To add support for a new language you have to do the following steps:
* Check out the source code of this plugin
* Open IDEA and install the following IDEA plugins:
  * PsiViewer
  * Lombok
* Open this project in IDEA and go to the project settings
  * Set up the project SDK (must be an Intellij Platform Plugin SDK, i.e. your Intellij installation directory)
  * The Intellij Platform Plugin SDK should use a JDK 8
* you have now two option:
  * FAST WAY (disable support for all unnecessary languages):
    * Open **File → Settings** and go to **Build, Execution, Deployment → Compiler → Excluded**
    * Exclude all sub directories of `src/de/endrullis/idea/postfixtemplates/languages/` except `java`
    * Open the file `plugin.xml` and go to the line

      `<codeInsight.template.postfixTemplateProvider language="JavaScript"`

      and comment out all `postfixTemplateProvider` for languages other than `Java`.
  * SLOW WAY (set up the full environment):
    * Install the following IDEA plugins:
      * Scala
      * Dart
      * Python
      * PHP
      * Rust
    * Open the project settings ...
* run the plugin project in IDEA once to test if the configuration works fine
* Create the necessary folders and files for the new language (in the following I use the variables `$languageId` and `$language` as placeholders in path names and file names, whereas `$language` denotes the real name, e.g. `SQL`, and `$languageId` denotes just an ID for the language (usually the lower case variant), e.g. `sql`):
  * create the folder `src/de/endrullis/idea/postfixtemplates/languages/$languageId`
  * copy all classes from `src/de/endrullis/idea/postfixtemplates/languages/javascript` to `src/de/endrullis/idea/postfixtemplates/languages/$languageId` by replacing each JavaScript occurrence by your language name or camel case language name (e.g. `Sql`)
  * add your class `${language}Lang` to the list `SupportedLanguages.supportedLanguages`.
  * create the folder `resources/postfixTemplates/Custom${language}StringPostfixTemplate`
  * copy all files from `resources/postfixTemplates/CustomJavaScriptStringPostfixTemplate` to `resources/postfixTemplates/Custom${language}StringPostfixTemplate`
  * add the following lines to the `plugin.xml`:

		<codeInsight.template.postfixTemplateProvider language="$language"
		                                              implementationClass="de.endrullis.idea.postfixtemplates.languages.$languageId.${language}PostfixTemplateProvider"/>
* Start the plugin and test if it works by opening any $language file and pressing *Shift+Alt+P*.  If you are offered to create a new template file, the file type detection works.
* Go back to a $language file and try to apply the `.example` template on any expression.  If it works all basic steps are done and you have an untyped postfix template support for $language.
* You can now try to add a typed postfix template support.  I suggest you to install the PsiViewer plugin to analyse the different expression types in IDEA.
