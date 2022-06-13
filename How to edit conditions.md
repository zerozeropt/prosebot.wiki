# How to edit conditions

```
|prosebot
  |contexts
    |<context>
      |managers
        |propertiesmanager.php
```

Conditions in Prosebot are context-dependent and constructed inside the PropertiesManager\<Context\> object. The PropertiesManager\<Context\> class should extend the PropertiesManager abstract class, as depicted in the [Prosebot Architecture](/Architecture.md).

There are two types of conditions: **properties** (array static::\$template_properties) and **#arg properties** (array static::\$template_arg_properties), both constructed and sorted inside the **public static function construct_properties()** method.
- **properties** - Global variables of the main entity to combine in template conditions.
```
"has_match_stat && fixture<5" => being MatchData the main entity, the match has a relevant statistic and belongs to one of the first four fixtures of the league.
```
- **#arg properties** - Properties of a sub-entity to combine in template conditions.
```
"text": "{template.goals%best_player}
------------------------------------------------
"goals": [{
    "text": "{#arg.goals} goals",
    "condition": "#arg.player_goals > 2"
}]
------------------------------------------------
    #arg.player_goals > 2
<=> best_player.player_goals > 2
<=> the best player scored more than 2 goals
```

For more details on the use of #Arg, please check the [Templates](/Templates.md) documentation.

Each property in the lists is a Property object, and should receive as parameters:
1. The name of the property;
2. The function with its return value, having as arguments an object of the main entity and an index;
3. The weight of the property, used to weight the conditions when choosing templates. The greater the weight of a fulfilled condition, the greater the probability of a template being chosen.

```
new Property('player_goal', function ($match, $n) {
    return strval($match->get_events()[$n]->get_scorer_n());
}, 10)
```