# How to edit entities tokens

```
|prosebot
  |contexts
    |<context>
      |entities
        |<entity>
```

In the Prosebot system each entity extends the EntityData class and implements the **compute_entities()** method, which constrcuts the list of tokens. Tokens are the variables that can be used in the templates. The lists of tokens are also used to generate automatically the dictionaries for each context.

```
protected static function compute_entities()
{
    static::$entities = [
        "winningless_streak" => new EntityGetterFlat("get_winningless_streak")
        (...)
    ];
}
```

Each token in the list is represented in the following format: 
```
"token name" => EntityGetter object
```
And is written in the template as so:
```
{token name}
```

The EntityGetter object tells the system how to get the value of the variable, and can be one of three types, each extending the EntityGetter abstract class:
- **EntityGetterFlat**
- **EntityGetterSub**
- **EntityGetterManager**

In the future, the user can expand the system by adding more types of EntityGetters, if needed. If so, please check the **get_entity()** method inside the entities.php file.

## EntityGetterFlat

```
construct($getter_function, $has_event = false)
```
\$getter_function - Name of the get method implemented by the Entity object that returns the variable's value.
\$has_event - Whether the getter function as an event key as argument.

Gets the value directly from the return value of a method inside the corresponding Entity object.

## EntityGetterSub

```
construct($getter_function, $classname, $has_event = false)
```
\$getter_function - Name of the get method implemented by the Sub-Entity($classname) that returns the variable's value.
\$classname - Name of the class of the entity that implements the method.
\$has_event - Whether the getter function as an event key as argument.

Gets the value from the return value of a method inside a Sub-Entity object. EntityGetterSub declarations are only used in entities lists inside of a class that extends the MainEntityData abstract class.

## EntityGetterManager

```
construct($manager_function, $arg_getter_function = "")
```
\$manager_function - Name of the method implemented by the EntitiesManager object that returns the variable's value.
\$arg_getter_function - Name of the get method implemented by the Entity object that returns the value of an argument used by the manager function.

Uses an EntitiesManager object to handle variation and get the value of the token.