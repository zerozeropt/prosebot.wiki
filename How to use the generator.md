# How to use the generator

## Get started

Prosebot was developed under PHP version 7.4.28.
To start the Prosebot application run:
```
cd prosebot
php -S localhost 8081
```

## Generate summaries

1. Choose a context from the options available and press "Go" (Fig. 1);
2. Then, choose the language and indicate the id of the main entity (Fig. 2):
    - Football:
        - Main entity: **Match**;
        - Available ids: 7808294, 8050334, 8613676;
        - In the football context there is still a *Show stats* checkbox to choose whether to show the statistics of the match.
    - Weather:
        - Main entity: **City**;
        - Available ids: 2267057, 2267095, 2735943, 3137405, 5879092.
3. Click in the *Submit* button and wait for Prosebot to generate the summary.

![Generator-1](/images/Generator-1.png)
<p align="center">
Fig. 1 - Choose context view
</p>

![Generator-2](/images/Generator-2.png)
<p align="center">
Fig. 2 - Generate summary view
</p>