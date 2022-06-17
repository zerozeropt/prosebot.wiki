```
|prosebot
  |grammars
```

In order to add a new language to the Prosebot system, the user should start by creating a folder and corresponding grammar file inside the grammars directory. The name of the folder and the \<*Lang*\> in the Grammar\<*Lang*\> class name should match.

```
Example for the English language:
|prosebot
  |grammars
    |en
      |grammar.php
```

In the Prosebot system, grammar is a set of connector forms and methods to achieve them. The grammar.php file should contain a grammar class declaration that extends the abstract Grammar class. Thus, it should declare the properties and implement the methods depicted below.

```
class GrammarEN extends Grammar
{
    // Properties
    private static $st_connector = " and ";
    private static $connectors = array();
    
    
    // Methods
    public static function get_st_connector() {}
    public static function get_connectors() {}
}
```

The list of connectors, $connectors, should be handled according to the rules described [here](How-to-edit-connectors).

Then, the user should write templates for the newly added language and insert them inside the intended context.

```
Example for the English language and the football context:
|prosebot
  |contexts
    |football
      |templates
        |en
```

To start using the new language, the user must add it to the languages array in the *global_vars.php* file.

```
function get_globals()
{
  $globals = [
      "languages" => [
        (...)
      ]
}
```

Finally, the user must also create a correspondence between the timezone and the language, according to the [PHP list of supported timezones](https://www.php.net/manual/en/timezones.php). The timezone does not need to match perfectly the language (e.g., timezone: Europe/London - language: English). Prosebot uses the timezone to convert time variables from the Portuguese timezone to the one specified.

```
function get_globals()
{
  $globals = [
      "languageToTimezone" => [
        (...)
      ]
}
```

Note: for the Football context, the user needs to add an EntitiesManager\<*Lang*\> for the language. The suggestion is to copy one of the examples provided for other languages and edit accordingly.

```
|prosebot
  |contexts
    |football
      |managers
        |<lang>
          |entitiesmanager.php
```