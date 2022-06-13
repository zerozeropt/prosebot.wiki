# How to use the templates management platform

The Templates Management Platform depends on interfaces provided by the Prosebot and Prosebot Editor, as described in the [Prosebot Architecture](/Architecture.md) document. See [Prosebot](/How%20to%20use%20the%20generator.md) and [Prosebot Editor](/Prosebot%20Editor.md) on how to get started with each.

## Get started

The web-app was developed under the CoreUI Free React Admin Template version 4.3.0.
To start the Templates Management Platform run:
```
cd web-app
npm install
npm start
```

## Import template file

To import a template file, the user needs to go to the *Import* page (Fig. 1) by choosing it in the side navigation bar. Then, the user needs to choose the context and the langauge and, finally, upload the file. The action is finished by pressing the *Save* button. The newly imported file should appear in:
```
|prosebot-editor
  |templates
    |<context>
      |<lang>
```

![Import Page](images/Import.png)
<p align="center">
Fig. 1 - Import Page
</p>

## View template file

On the right side of the home page, the user should see a list of all the available template files and on the top of it inputs to switch between contexts and languages. By clicking in one of the files items, a view of the internal data of the file will open showing the template keys. The same way, the user can click in each key to open it and see the corresponding templates (Fig. 2).

![File View](images/TMP-2.png)
<p align="center">
Fig. 2 - File View
</p>

## Manage template files

It is possible to see, add, edit, delete and validate template files through simple interface interactions.
- Add file: press the *Add file +* button, give it a name (default: filename) and save.
- Rename file: press the arrow alongside the name of the template file, choose *Edit*, rename the file and save.
- Delete file: press the arrow alongside the name of the template file, choose *Delete* and confirm when the pop-up appears (Fig. 3).
- Validate file: open the file and press *Validate file*.

![Delete Pop-up](images/TMP-3.png)
<p align="center">
Fig. 3 - Delete Pop-up
</p>

## Manage template keys

The user can see, add, edit and delete template keys.
- Add key: press the *Add key +* button, give it a name (default: template) and save.
- Rename key: press the arrow alongside the name of the template key, choose *Edit*, rename the key and save (Fig. 4).
- Delete key: press the arrow alongside the name of the template key, choose *Delete* and confirm when the pop-up appears.

![Rename Key View](images/TMP-4.png)
<p align="center">
Fig. 4 - Rename Key View
</p>

## Manage templates

The user can see, add, edit, delete and validate single templates.
- Add template to key: with a template key opened, press the *Add template +* button, write the text and the condition (default: empty) and save. The system will automatically validate the pair and ask for confirmation in the existence of errors.
- Edit template: click the pencil icon, edit the template and save (Fig. 5).
- Delete template: click the trash icon and confirm when the pop-up appears.
- Validate template: click the *Validate* button and check for error messages on the screen (Fig. 6).

![Edit Template View](images/TMP-5.png)
<p align="center">
Fig. 5 - Edit Template View
</p>

![Template Validation](images/TMP-6.png)
<p align="center">
Fig. 6 - Template Validation
</p>

