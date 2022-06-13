# Architecture

## Components Diagram

Starting with a higher level of abstraction, the diagram of the components (Fig. 1) depicts an overview of the entire system. It features three major components and corresponding interfaces: Prosebot, Prosebot Editor, and Templates Management Platform.

[Prosebot](/Prosebot.md) is the natural language generator written in PHP that has stored sample data and templates JSON files and is capable of producing articles and validating the writing correction of the templates. It provides an API to the Templates Management Platform to validate the templates' writing.

[Prosebot Editor](/Prosebot%20Editor.md) is an auxiliary component written in PHP that provides a copy of the template files and an API for their management. With this extra component, it is possible to preserve the templates stored in the Prosebot system while using the Templates Management Platform.

The [Templates Management Platform](/Templates%20Management%20Platform.md) is a React JS platform that provides a user-friendly interface for helping with creating, editing, deleting, and validating templates.

![Components Diagram](images/ComponentsDiagram.drawio.svg)
<p align="center">
Fig. 1 - Components Diagram
</p>

## Activity Diagram

The activity diagram (Fig. 2) shows the flow control of the Prosebot's generator, all the activities, and main objects created and used from the initial state to the production of the article.

Initially, the user has to choose the context of the article. Currently, Prosebot includes two contexts: football and weather. Then, the user needs to specify the language and the id of the main entity and click on the submit button. From now on, the generator algorithm will create a TemplatesManager object for the given context and execute some activities. In turn, the TemplatesManager will create an EntitiesManager object to handle entities' text variations according to language and position in the article, a PropertiesManager object to construct templates' conditions, and the main entity object (e.g., MatchData, CityData). The main entity object is responsible for creating and populating itself and its sub-entities (e.g., CompetitionData, PlayerData, etc.) by using a DataFetcher object that fetches data from a location, which can be an API endpoint or a directory path to some samples. In addition, the TemplatesManager will also load the template files, each representing a part of the article (e.g., title, intro, final, etc.). For each file loaded, it will filter its templates with the support of the conditions created by the PropertiesManager and get the valid ones. From the filtered templates, one is chosen according to weight and a randomness algorithm. Finally, with the help of the EntitiesManager and the lists of tokens for each entity (main and sub), the generator can replace the template's tokens with values and write and assemble the paragraphs of the article.

![Activity Diagram](images/ActivityDiagram.drawio.svg)
<p align="center">
Fig. 2 - Activity Diagram
</p>

## Class Diagram

The classes (Fig. 3) are divided into five categories regarding their functionality in the system:
- Green: Grammar related classes;
- Blue: Managers;
- Red: Entities parent classes;
- Purple: Entities getters;
- Yellow: Templates validation.

The upper mentioned classes are context-independent and part of the core system of Prosebot. The remaining classes in white are created according to the necessity for the context in use. The example provided in the diagram represents the football context, its entities and managers.

![Class Diagram](images/ClassDiagram.drawio.svg)
<p align="center">
Fig. 3 - Class Diagram
</p>