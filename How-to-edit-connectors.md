```
|prosebot
  |grammars
    |<lang>
      |grammar.php
```

Connectors in Prosebot are context-independent and different for each language. They adopt the correct form in the text depending on the number and gender of the attached noun. The lists of connectors can be seen in the grammar.php file of the corresponding language in "Name => \[SM, SF, N, PM, PF\]" or "Name => function" formats. Examples of connectors declarations:
```
(array format)     "a" => ["ao", "à", "a", "aos", "às"]
(function format)  "cardional" => "cardinal"
```

- **Name** relates to the connector's name and is the form used to write in a template. For example, in "{a%loser.name}", "a" is the name of the connector;
- **SM** - Singular Masculine form of the connector ("ao");
- **SF** - Singular Feminine form of the connector ("à");
- **N** - Neutral form of the connector ("a"), equal to **Name** by standard but not mandatory;
- **PM** - Plural Masculine form of the connector ("aos");
- **PF** - Plural Feminine form of the connector ("às");
- **function** - If a function name is provided instead of an array of connector forms, then the connector is replaced in the text by the function's return value. The function name must correspond to an existing function declaration, or the program will raise errors. A connector function should always have three parameters, in the following order: $gender (NameGender), $number (NameNumber), and $text (string).

A user can add, edit or delete connectors by editing the list of connectors and following the patterns mentioned above.