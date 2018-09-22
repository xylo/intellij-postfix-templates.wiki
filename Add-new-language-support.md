To add support for a new language you have to do the following steps:
* Check out the plugin
* Set up IDEA to be able to compile and to start the plugin
* Create the necessary folders and files for the new language (in the following I use the variables `$languageId` and `$language` as placeholders in path names and file names, whereas `$language` denotes the real name, e.g. `SQL`, and `$languageId` denotes just an ID for the language (usually the lower case variant), e.g. `sql`):
  * create the folder `src/de/endrullis/idea/postfixtemplates/languages/$languageId`
  * copy all classes from `src/de/endrullis/idea/postfixtemplates/languages/javascript` to `src/de/endrullis/idea/postfixtemplates/languages/$languageId` by replacing each JavaScript occurrence by your language name or camel case language name (e.g. `Sql`)
  * add your class `${language}Lang` to the list `SupportedLanguages.supportedLanguages`.
  * create the folder `resources/postfixTemplates/Custom${language}StringPostfixTemplate`
  * copy all files from `resources/postfixTemplates/CustomJavaScriptStringPostfixTemplate` to `resources/postfixTemplates/Custom${language}StringPostfixTemplate`
  * add the following lines to the `plugin.xml`:

		<codeInsight.template.postfixTemplateProvider language="$language"
		                                              implementationClass="de.endrullis.idea.postfixtemplates.languages.$languageId.${language}PostfixTemplateProvider"/>
