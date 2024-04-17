> Link to « [_submit my custom template to be part of **Confluence Template Gallery**_](https://community.atlassian.com/t5/Confluence-discussions/Your-Name-Here-Submit-a-Confluence-Template/td-p/1255521) »

&nbsp;

## Templates

* https://www.atlassian.com/software/confluence/templates


## Available colors

### UI colors

| Color | hex| Context
| :--- | :---: | :---
| Lighter gray | `#fafbfc` | Sidebar background-color
| Light gray | `#ebecf0` | Sidebar’s buttons background on _Active_ state
| Gray | `#ecedf0` | Toolbar’s buttons background on _Hover_ state
| Blue | `#0052cc` | Primary buttons background
| Dark blue | `#42526e` | Toolbar icon color
| Darker blue | `#32435f` | Toolbar’s buttons background on _Active_ state + Tooltips background-color


### Text colors

| Density | Gray | Info | Aqua | Success | Warning | Error | Note
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---:
| Saturated   | `#172b4d` | `#0747a6` | `#008da6` | `#006644` | `#ff991f` | `#bf2600` | `#403294`
| Base        | `#97a0af` | `#4c9aff` | `#00b8d9` | `#36b37e` | `#ffc400` | `#ff5630` | `#6554c0`
| Desaturated | `#fff` | `#b3d4ff` | `#b3f5ff` | `#abf5d1` | `#fff0b3` | `#ffbdad` | `#eae6ff`

![Confluence text colors](https://i.imgur.com/GX2JUEl.png)


### Table cells background-colors

| Density | Gray | Info | Aqua | Success | Warning | Error | Note
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---:
| Saturated   | `#b3bac5` | `#4c9aff` | `#79e2f2` | `#57d9a3` | `#ffc400` | `#ff8f73` | `#998dd9`
| Base        | `#f4f5f7` | `#b3d4ff` | `#b3f5ff` | `#abf5d1` | `#fff0b3` | `#ffbdad` | `#c0b6f2`
| Desaturated | `#fff` | `#deebff` | `#e6fcff` | `#e3fcef` | `#fffae6` | `#ffebe6` | `#eae6ff`

![Confluence cell background colors](https://i.imgur.com/mwle3gK.png)


### Alert containers

| Macro name | French macro name | Color | Background | Icon color 
| :--- | :--- | :--- | :---: | :---: 
| **Info panel**<br>_A detail of no consequence._ | **Volet d’informations**<br> _Un détails sans conséquence._ | Blue | `#deebff` | `#0052cc` 
| **Note panel**<br>_An important observation._ | **Panneau de notes**<br>_Une observation importante._ | Indigo | `#eae6ff` | `#5243aa` 
| **Success panel** | **Panneau de réussite** | Green | `#e3fcef` | `#00875a` 
| **Warning panel** | **Panneau d’avertissement** | Yellow | `#fffae6` | `#ff991f` 
| **Error panel** | **Panneau d’erreur** | Red | `#ffebe6` | `#de350b` 


&nbsp;

## Macros 

### Formatting

Useful for template layouts

![Excerpt vs Extrait](https://i.imgur.com/Pr9GAft.png)

| Macro name | Description (En) | French name | French description |
| :---: | --- | :---: | --- |
| **Children Display** | Lists a page's children and their descendant pages. | **Affichage des enfants** | Répertorier tous les enfants d’une page (et peut-être leurs enfants). |
| **Page Tree** | Renders a page tree. | **Arborescence de page** | Affiche l’arborescence des pages. |
| **Table Of Contents** | Creates a Table of Contents for the current page based on headings in the page. | **Sommaire** | Crée une table des matières pour la page en cours en fonction des en-têtes de la page. |
| **Excerpt** | Marks part of the page's content for use by other macros. | **Extrait** | Marquer une section d’une page en tant qu’extrait des résumés des pages. |
| **Excerpt Include** | Displays the excerpted contents from another page within the same space. | **Inclusion d'extrait** | Inclure l’extrait d'une page dans une autre page. |
| **Expand** | This macro displays a toggle an accordeon controller that expandable/collapsible his content within your page. By default it is collapsed. | **Développer** | Ce marco affiche un contrôleur (de style accordéon) qui permet de basculer la visibilité de son contenu à même la page. |
| **Panel** | This macro displays a set `panel-header` (_optional_) and `panel-body` blocks of text within a customizable panel. | **Volet**  | Ce marco affiche une section titre (_optionnelle_) et une section de contenu dans une boîte pour mettre en évidence son contenu. |


### Inserting code

| Macro name | Description (En) | French name | French description |
| :---: | --- | :---: | --- |
| **Code Snippet** | _Macro to format blocks of source-code or XML._ | **Bloc de code** | _Macro pour formater les blocs de code source ou XML._
| **Iframe** | _Add a URL source to be contained within an iframe to your page._ | **Inclusion d’HTML** | _Permet l’inclusion d’un fichier HTML externe dans une page Confluence._

### Inserting widgets

| Macro name | Description (En) | French name | French description |
| :---: | --- | :---: | --- |
| **Widget Connector** | Embed YouTube videos, CodePen emulators, Flickr slideshows, Twitter streams, Google Docs and other content from the web. | **Connecteur de gadgets** | Intégrez des vidéos YouTube, des émulateurs de CodePen, des diaporamas Flickr, des fils Twitter, des Google Docs and d'autre contenus depuis le web. |

&nbsp;

## Content design tips

### Space overview header image

> [_What are the dimensions?_](https://community.atlassian.com/t5/Confluence-questions/What-dimensions-are-best-for-an-image-header-on-a-space-homepage/qaq-p/1285088)

1. `192px` : Max height dimension
1. `13.255:1` : Image ratio