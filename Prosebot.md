# Prosebot

Prosebot is a template-based natural language generation application. It receives as input template JSON files and domain data in JSON or XML format and produces summaries for the given context.
The Prosebot system is composed of core context-independent classes and context-dependent classes and elements for each included domain. For more details on the architecture, how to expand and use the tool, please check the [Prosebot Documentation](/Prosebot%20Documentation.md).

Context-independent:
- Grammar classes to handle the supported languages;
- A [templates validation algorithm](/Templates%20Validation%20Algorithm.md);
- An API for getting the list of languages, the list of contexts and validating the writing of the templates;
- An abstract data fecther;
- Abstract managers for handling properties (conditions), entities and templates.

Context-dependent:
- Classes:
    - Entities;
    - Data fetcher;
    - Managers for handling properties (conditions), entities and templates.
- Other elements:
    - Dictionary JSON file;
    - Sample data in JSON or XML format;
    - Template JSON files.

Prosebot delivers also an API for templates validation:

| Method | Status codes  | URL | Params | Data | Description |
| ------ | ------------- | --- | ------ | ---- | ----------- |
| GET    | 200 (Success) | /api/contexts/get_contexts.php | - | - | Get list of available contexts |
| GET    | 200 (Success) | /api/contexts/get_languages.php | - | - | Get list of available languages |
| POST   | 200 (Success), 400 (Failure) | /api/validator/file.php | context, lang | data | Validate template file data |
| POST   | 200 (Success), 400 (Failure) | /api/validator/template.php | context, lang | text, condition | Validate single template text-condition pair |

## Tutorial

See [how to use the generator](/How%20to%20use%20the%20generator.md) and the [templates validation algorithm](/Templates%20Validation%20Algorithm.md).
