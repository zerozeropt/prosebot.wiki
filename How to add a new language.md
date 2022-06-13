# How to add a new language

```
|prosebot
  |grammars
```

In order to add a new language to the Prosebot system, the user should start by creating a folder and corresponding grammar file inside the grammars directory.

```
Example for the English language:
|prosebot
  |grammars
    |en
      |grammar.php
```

In the Prosebot system, a grammar is a set of connector forms and methods to achieve them. The grammar.php file should contain a grammar class declaration that extends the abstract Grammar class. Thus, it should declare the properties and implement the methods depicted below.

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

The list of connectors, $connectors, should be handled according to the rules described in [here](/How%20to%20edit%20connectors.md).

Finally, the user should write templates for the newly added language and insert them inside the intended context.

```
Example for the English language and the football context:
|prosebot
  |contexts
    |football
      |templates
        |en
```