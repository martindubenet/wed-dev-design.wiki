&#91;&nbsp; [Figma 101](/martindubenet/wed-dev-design/wiki/app-•-Figma-101) &nbsp;&#93;&#91;&nbsp; _Figma components with props_  &nbsp;&#93;

# Figma components with props

## _Props_ as in « _Available Properties_ »

Instead of displaying all of your component's variants in a Design System file since we can now rely on properties, just as developers do within their ReactJS or VueJS templating files. The advantage with this feature is that the component now contains all his allowed variants within himself.

So everytime a new version of that component is saved and pushed on Figma's server everywhere the component is used gets the added features (and fixes).

### 4 types of properties

| Type | Description | UI within Figma's right sidebar
| :-- | :-- | :--
| Instance Swap || Dropdown
| Text || Text input
| Bolean || Switch (toggle)
| Variant | A duplicated (child) component that either is styled differently according to the parent in which he is used, or is an interactive component. |

Component properties can be created from two levels: the parent layer or the child layer of a main component or component set. [Learn about the relationship between parent and child layers →](https://help.figma.com/hc/en-us/articles/360039959014-Parent-child-and-sibling-relationships)

## Tutorials

* [Figma Design](https://help.figma.com/hc/en-us/categories/360002042553-Figma-Design) ➥ [Build design systems](https://help.figma.com/hc/en-us/sections/23536356509975-Build-design-systems) ➥ [Components](https://help.figma.com/hc/en-us/sections/4403935997847-Components) ➥ [**Create and manage component properties**](https://help.figma.com/hc/en-us/articles/8883756012823-Create-and-manage-component-properties)
* YouTube [Figma tutorial: Component properties](https://www.youtube.com/watch?v=iIq8FLt1hUY)
   > Play with Figma's [_Component Properties Playground_ file](https://www.figma.com/community/file/1100581138025393004) while following the tutorial.