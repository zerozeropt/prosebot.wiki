# Templates Validation Algorithm

An algorithm to validate the writing correction of Prosebot's templates. It encompasses different methods and settings of execution which are described below.

## Execution Methods

1. **Full validation**
    Validate syntactic rules described in [Templates](/Templates.md) and check if the entities used are defined in the _vars.json_ file.
2. **No entities definition check**
    Validate syntactic rules but without checking if the entities used are defined.
4. **Get entities names**
    Validate syntactic rules, do not check if the entities  used are defined and print the names of the entities separated by their type: property, entity, property of an entity, link and connector (divided by language).
    
### Execution Settings

1. **Languages** input
    - Brazilian Portuguese
    - English
    - Portuguese
    - Spanish
2. **Hierarchy** checkbox
    - Checked = traverse the tree hierarchy, leave out of the validation the templates which are not mentioned by parent nodes; print warnings if a template key is defined but not traversed by the tree hierarchy.
    - Not checked = validate all template nodes.
3. **Choose file** input
    - Choose the template JSON file to validate.
4. **Text-Condition** inputs
    - Validate a single "text" and/or "condition".
    - It does not check if a "template_name" is defined.
5. **Validate all**
    - Validate all templates for a language and context.
6. **Validate and get status**
    - Validate a text-condition pair and get status.
    - Status options: \[1, "Success"\] or \[0, $Error\], $Error in one of the [following formats](##Types-of-errors).
7. **Generate dictionary**
    - Generate for a context the *vars.json* file to be used in the validation process.

## Types of errors

```
1. Error: [$path] - Missing “text” key on element
2. Error: [$path] - Missing “condition” key on element
3. Error: [$path] - Missing “$bracket” on chunk “$chunk”
4. Error: [$path] - Expected “$expected”, found “$found”
5. Error: [$path] - Wrong token construction: “{$token}”, $explanation
6. Error: [$path] - Wrong construction: “{$construct}”, $explanation
7. Error: [$path] - Wrong condition construction: “{$condition}”, $explanation
8. Error: [$path] - Invalid variable name: “$variable”
9. Error: [$path] - Wrong boolean expression construction: “$expression”
10. Error: [$path] - Wrong link construction: “$link”, $explanation
11. JSON validation errors
```

## Types of warnings

```
1. Warning: Directory is empty
2. Warning: “$unused_template” defined but never used
3. Warning: [$path] - Invalid variable name: “$variable”
4. Warning: [$path] - Wrong token construction: “{$template}”, template not defined
```