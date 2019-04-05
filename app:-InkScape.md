# Inkscape

http://www.inkscape.org/

## Required plugin

### [SVGO-inkscape](/juanfran/svgo-inkscape)

> The default Inkscape SVG files require a lot of inkscape metadata for edition purposes since SVG is the default file extension at inkscape. Using SVGO we can remove a lot of redundant and useless information such as editor metadata, comments, hidden elements, default or non-optimal values and other stuff that can be safely removed or converted without affecting SVG rendering result.

#### [SVGO](/svg/svgo) 

**SVG Optimizer** is a Nodejs-based tool for optimizing SVG vector graphics files.

* **Useful parameters** : https://github.com/svg/svgo#what-it-can-do
    * cleanupAttrs
    * removeComments
    * removeUselessDefs
    * removeEmptyContainers
    * removeViewBox --OR-- ~removeDimensions~
    * convertColors
    * prefixIds
    * removeDimensions --OR-- ~removeViewBox~
    * addClassesToSVGElement
    * removeOffCanvasPaths