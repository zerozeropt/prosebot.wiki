Prosebot Editor is an auxiliary component to the Prosebot system with a copy of the template files directory and an API for their management. This component exists so that a user of the Templates Management Platform cannot edit Prosebot templates directly, thus turning the system safer.

Prosebot Editor is composed of:
- Templates directory
    - Football;
    - Weather.
- API endpoints for managing the templates directory.

## API

| Method | Status codes | URL | Params | Data | Description |
| ------ | ------------ | --- | ------ | ---- | ----------- |
| DELETE | 200 (Success), 400 (Failure) | /api/delete.php | context, lang, name | - | Delete template file |
| GET    | 200 (Success), 400 (Failure) | /api/get_files_names.php | context, lang | - | Get template files names |
| GET    | 200 (Success), 400 (Failure) | /api/get_file_data.php | context, lang, path | - | Get the data of a specific template file |
| POST   | 200 (Success), 400 (Failure) | /api/create.php | context, lang | file, name | Create a template file |
| PUT    | 200 (Success), 400 (Failure) | /api/update.php | context, lang, name | file | Edit the data of a template file |
| PUT    | 200 (Success), 400 (Failure) | /api/rename_file.php | context, lang, name | filename | Rename a template file |

## Get started

Requirements:
- PHP version 7.4.28.

To start the Prosebot Editor API run:
```
cd prosebot-editor
php -S localhost 8080
```