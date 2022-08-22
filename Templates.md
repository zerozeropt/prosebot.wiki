## JSON root

Instantiate a new template leaf in the JSON hierarchy.

### Rules

- JSON has to be valid, following JSON syntax rules;
- A **key** should have a valid variable name: do not have spaces, do not start with numbers or special characters (_w_);
- A **key** represents a template name.

```
Wrong key variable names:
"half-time": [],
"final-time": [],

Correct key variable names:
"half_time": [],
"final_time": [],
```

## Element

Instantiate a new text possibility for a situation in which the condition is fulfilled.

### Rules

- Each element must have **text** and **condition** keys.

```
"half_time": [
    {
        "text": "A primeira parte chegou ao fim sem golos.",
        "condition": "total_goals==0"
    },
    {
        "text": "\u003Cp\u003E\r\n\tA primeira metade terminou sem que nenhuma equipa tivesse marcado.\u003C\/p\u003E\r\n",
        "condition": "total_goals==0"
    }
],
```

## Text

The content to be written.

### Rules

- Text can be just a **string**, including **empty string** ("");
- Text is a set of **strings** and **tokens**;
- **Strings** in text cannot have **{** or **}**;
- Text can include tokens in **{token}** format.

```
"text": "{template.time}, {player.name} podia ter marcado {por%team.name} {team.name}, mas {goalkeeper.name} defendeu a grande penalidade."
```

## Token

Specific part of the text to be replaced with the content of a variable.

### Rules

- Token cannot be null;
- One of the following format options: 
    1. **template.template_name[%entity]**
        - template - string “template”;
        - template_name - name of a template in a valid variable format (_w_);
        - %entity - (optional) % followed by the name of an entity in a valid variable format or **#arg**; used to pass an entity as argument of the next template in the hierarchy;
        - the algorithm will look for _text-condition elements_ in the template leaf given by **template_name**
        ```
        {template.score}
        {template.team_form%away_team}
        {template.form_type%#arg}
        ```
    2. **entity.property** 
        - entity - name of an entity in a valid variable format or **#arg**;
        - property - name of an entity's property in a valid variable format.
        ```
        {best_player.name}
        {#arg.name}
        ```
    3. **property**
        - property - name of a property in a valid variable format.
        ```
        {fixture}
        ```
    4. **connector%token**
        - connector - one of the connector formats presented [below](#Connector);
        - token - either **entity.property** or **property**.
        ```
        {de%competition.name}
        ```
    5. **@linkname** string **\u003C\/a\u003E** (= <\/a>)
        - link_name - name of a link in a valid variable format; it should end in "_link".
        - creates a hyperlink in the string between the {token} and <\/a>
        ```
        {@edition_link} tabela\u003C\/a\u003
        ```
        
## Connector

Instantiates a preposition to link sentences and words by the correct number (singular/plural) and gender (feminine/masculine).

### Rules

- Connector cannot be null;
- One of the following format options: 
    1. **connector_name**
        - connector_name - string of a connector.
        ```
        de%competition.name
        ```
    2. **s:**[**string**]**|p:string**
        - s:[string] - singular form, string is optional;
        - p:string - plural form.
        ```
        s:ampliou|p:ampliaram%team.name
        s:|p:m%#arg.name
        ```
    3. **f:string|m:string**
        - f:string - feminine form;
        - m:string - masculine form.
        ```
        f:decisiva|m:decisivo%decisive_player.name
        ```
        
## Condition

The condition to be fulfilled.

### Rules

- Condition can be the **empty string** (= no condition);
- Condition must be a boolean expression;
- Condition has equal numbers of opening **(** and closing parentheses **)**;
- At each place of the condition the number of appearances of closing parentheses **)** should always be less or equal to the number of appearances of opening parentheses **(**.
- A closing parentheses **)** cannot be immediately followed by an opening parentheses **(**;
- A condition cannot start or end with **&&, ||, >=, <=, <, >, == or !=** (symbols);
- Symbols cannot be immediately followed by other symbols;
- Boolean expressions can be equations, inequations, or variables in [[**!**]**entity.**]**property** format, linked by boolean operators **&&** (and) and **||** (or);
- A boolean expression cannot be just a **number** or a **string**.

```
"condition": "#arg.is_positive && #arg.key==\"corner\""
```

## Equation

- One of the following format options:
    1. left_hand **==** right_hand
    2. left_hand **!=** right_hand
```
final_score_diff == 0
extra_time!=\"PEN\"
```

## Inequation

- One of the following format options:
    1. left_hand **>=** right_hand
    2. left_hand **>** right_hand
    3. left_hand **<=** right_hand
    4. left_hand **<** right_hand
```
minute<46
minute >= 41
```

## Vocabulary

- [Football](Football-Vocabulary)
- [Weather](Weather-Vocabulary)


### Connectors

#### Brazilian Portuguese:
```
a%
cardinal%
cardinal_fem%
de%
em%
o%
ordinal%
ordinal_fem%
ordinal_num%
ordinal_fem_num%
por%
```
|Name|Neutral|Singular Feminine|Singular Masculine|Plural Feminine|Plural Masculine|
|----|-------|-----------------|------------------|---------------|----------------|
|a|a|à|ao|às|aos|
|cardinal|--|uma, duas, _number_|um, dois, _number_|--|--|
|cardinal_fem|--|uma, duas, _number_|--|--|--|
|de|de|da|do|das|dos|
|em|em|na|no|nas|nos|
|o|empty string|a|o|as|os|
|ordinal|--|primeira, segunda, _number_ ª|primeiro, segundo, _number_ º|primeiras, segundas, _number_ ªs|primeiros, segundos, _number_ ºs|
|ordinal_fem|--|primeira, segunda, _number_ ª|--|primeiras, segundas, _number_ ªs|--|
|ordinal_fem_num|--|1ª, 2ª, _number_ ª|--|1ªs, 2ªs, _number_ ªs|--|
|ordinal_num|--|1ª, 2ª, _number_ ª|1º, 2º, _number_ º|1ªs, 2ªs, _number_ ªs|1ºs, 2ºs, _number_ ºs|
|por|por|pela|pelo|pelas|pelos|
    
#### English:
```
cardinal%
ordinal_num%
```
|Name|Result|
|----|------|
|cardinal|one, two, _number_|
|ordinal_num|1st, 2nd, 3rd, 4th, _number_ th|

#### European Portuguese:
```
a%
cardinal%
cardinal_fem%
de%
em%
o%
ordinal%
ordinal_fem%
ordinal_fem_num%
ordinal_num%
por%
```
|Name|Neutral|Singular Feminine|Singular Masculine|Plural Feminine|Plural Masculine|
|----|-------|-----------------|------------------|---------------|----------------|
|a|a|à|ao|às|aos|
|cardinal|--|uma, duas, _number_|um, dois, _number_|--|--|
|cardinal_fem|--|uma, duas, _number_|--|--|--|
|de|de|da|do|das|dos|
|em|em|na|no|nas|nos|
|o|empty string|a|o|as|os|
|ordinal|--|primeira, segunda, _number_ ª|primeiro, segundo, _number_ º|primeiras, segundas, _number_ ªs|primeiros, segundos, _number_ ºs|
|ordinal_fem|--|primeira, segunda, _number_ ª|--|primeiras, segundas, _number_ ªs|--|
|ordinal_fem_num|--|1ª, 2ª, _number_ ª|--|1ªs, 2ªs, _number_ ªs|--|
|ordinal_num|--|1ª, 2ª, _number_ ª|1º, 2º, _number_ º|1ªs, 2ªs, _number_ ªs|1ºs, 2ºs, _number_ ºs|
|por|por|pela|pelo|pelas|pelos|

#### Italian:
```
a%
cardinal%
cardinal_fem%
da%
di%
in%
ordinal%
ordinal_fem%
ordinal_fem_num%
ordinal_num%
e%
il%
e_il%
a_il%
da_il%
di_il%
in_il%
su_il%
```
|Name|Neutral|Singular Feminine|Singular Masculine|Plural Feminine|Plural Masculine|
|----|-------|-----------------|------------------|---------------|----------------|
|a|a|alla|al|alle|ai|
|cardinal|--|una, due, _number_|un, due, _number_|--|--|
|cardinal_fem|--|una, due, _number_|--|--|--|
|da|da|dalla|dal|dalle|dai|
|di|di|della|del|delle|dei|
|in|in|nella|nel|nelle|nei|
|ordinale|--|prima, seconda, _number_ a|primo, secondo, _number_ o|prime, seconde, _number_ e|primi, secondi, _number_ i|
|ordinal_fem|--|prima, seconda, _number_ a|--|prime, seconde, _number_ e|--|
|ordinal_fem_num|--|1a, 2a, _number_ a|--|1e, 2e, _number_ e|--|
|ordinal_num|--|1a, 2a, _number_ a|1o, 2o, _number_ o|1e, 2e, _number_ e|1i, 2i, _number_ I|

| "e" variations | Scenario                                              
|-------------------|-------|
| ed | Beginning in "i" or "e" |
| e  | Other words |

| "il" variations | Scenario                                              | Number  |
|-------------------|-----------------------------------------------------|---------|
| l'          | Beginning in vowel                                       | Singular |
| la          | Feminine beginning in consonant                          | Singular |
| lo          | Masculine beginning in "s" or "z" + consonant            | Singular |
| il          | Other masculine words                                    | Singular |
| le          | Feminine                                                 | Plural   |
| gli         | Masculine beginning in vowel or in "s" or "z" + consonant  | Plural   |
| i           | Other masculine words                                    | Plural   |

|Name|Preposition|il|lo|l'|la|i|gli|le|
|----|-----------|--|--|--|--|-|---|--|
|a_il|a|al|allo|all'|alla|ai|agli|alle|
|da_il|da|dal|dallo|dall'|dalla|dai|dagli|dalle|
|di_il|di|del|dello|dell'|della|dei|degli|delle|
|e_il|e|ed il|e lo|e l'|e la|ed i|e gli|e le|
|in_il|in|nel|nello|nell'|nella|nei|negli|nelle|
|su_il|su|sul|sullo|sull'|sulla|sui|sugli|sulle|

#### Spanish:
```
a%
cardinal%
cardinal_fem%
de%
el%
ordinal%
ordinal_fem%
ordinal_fem_num%
ordinal_num%
```
|Name|Neutral|Singular Feminine|Singular Masculine|Plural Feminine|Plural Masculine|
|----|-------|-----------------|------------------|---------------|----------------|
|a|a|a|al|a las|a los|
|cardinal|--|una, dos, _number_|uno, dos, _number_|--|--|
|cardinal_fem|--|una, dos, _number_|--|--|--|
|de|de|de la|del|de las|de los|
|el|empty string|la|el|las|los|
|ordinal|--|primera, segunda, _number_ ª|primero, segundo, _number_ º|primeras, segundas, _number_ sª|primeros, segundos, _number_ sº|
|ordinal_fem|--|primera, segunda, _number_ ª|--|primeras, segundas, _number_ ªs|--|
|ordinal_fem_num|--|1ª, 2ª, _number_ ª|--|1ªs, 2ªs, _number_ ªs|--|
|ordinal_num|--|1ª, 2ª, _number_ ª|1º, 2º, _number_ º|1ªs, 2ªs, _number_ ªs|1ºs, 2ºs, _number_ ºs|

