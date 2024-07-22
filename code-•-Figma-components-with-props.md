&#91;&nbsp; [Figma 101](/martindubenet/wed-dev-design/wiki/app-•-Figma-101) &nbsp;&#93;&#91;&nbsp; _Figma components with props_  &nbsp;&#93;&#91;&nbsp; [Figma for React code](/martindubenet/wed-dev-design/wiki/code-•-Figma-for-React-code/) &nbsp;&#93;

# Figma components with props

## [Building flexible components with "slots"](https://www.figma.com/community/file/969234311094210750)

We often find ourselves creating lots of different variations of similar components, this can be tedious and difficult to maintain. Using a technique called « **_slots_** », we can swap out components very easily from a single component. This gives our teams flexibility to create new designs whilst still using the guidelines from our design system.

* [2021 tutorial on YouTube](https://www.youtube.com/watch?v=FOGgsPz3UTk) with it's related [Figma file](https://www.youtube.com/watch?v=FOGgsPz3UTk)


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

### Managing existing components

* Until Figma optimise it a plugin « [_Safely **delete components**_](https://www.figma.com/community/plugin/746849770992339499/safely-delete-components) » is available.
* Forum : [_How to **delete a property variant**_](https://forum.figma.com/t/how-to-delete-a-variant-property/22940)

### Figma documentation

* [Component Properties Playground](https://www.figma.com/community/file/1100581138025393004) (figma design file)
* [Figma Design](https://help.figma.com/hc/en-us/categories/360002042553-Figma-Design) ➥ [Build design systems](https://help.figma.com/hc/en-us/sections/23536356509975-Build-design-systems) ➥ [Components](https://help.figma.com/hc/en-us/sections/4403935997847-Components) ➥ [**Create and manage component properties**](https://help.figma.com/hc/en-us/articles/8883756012823-Create-and-manage-component-properties)

&nbsp;

## Video tutorials

### [_Component properties_ video tutorial](https://www.youtube.com/watch?v=iIq8FLt1hUY) from Figma's YouTube channel

> Play with Figma's [_Component Properties Playground_ file](https://www.figma.com/community/file/1100581138025393004) while following the tutorial.

1. [01:18 - Introduction to the **4 Types** of properties](https://youtu.be/iIq8FLt1hUY?si=doHHFL9hLBnQqx0m&t=78)
1. [02:32 - **Instance swap** property](https://youtu.be/iIq8FLt1hUY?si=NgYPs68YPImSyWFw&t=152)
1. [03:39 - **Text** property](https://youtu.be/iIq8FLt1hUY?si=EMV-L3urAJ88gw6P&t=219)
1. [04:07 - **Boolean** property](https://youtu.be/iIq8FLt1hUY?si=aYcA77AEi3ADUxls&t=249)
1. [05:24 - **Apply component** properties](https://youtu.be/iIq8FLt1hUY?si=LcvLs1clKgZ4xYNs&t=324)
1. [05:53 - **Variant** property](https://youtu.be/iIq8FLt1hUY?si=Ymv1OP6NpcZuMbT7&t=353)
1. [07:36 - **Example of editing** an E-commerce card component](https://youtu.be/iIq8FLt1hUY?si=d9jWxdILH4Rcg-u5&t=456)
1. [09:26 - **Add component properties** to an existing variaty of buttons from a Design System](https://youtu.be/iIq8FLt1hUY?si=TsXqUxI6fRLnMmaa&t=566)
   1. [12:04 - Set-up a **Left icon**](https://youtu.be/iIq8FLt1hUY?si=x5J-niGqTHRdoFNO&t=724)
   1. [12:58 - Set-up the **Right icon**](https://youtu.be/iIq8FLt1hUY?si=2wPwhO2x6h0pujou&t=778)
   1. [14:18 - Set-up the **text layer**](https://youtu.be/iIq8FLt1hUY?si=R1wq6teoa0_P6gPw&t=858)
   1. [16:07 - **Clean up** by removing obsolete props](https://youtu.be/iIq8FLt1hUY?si=PsYTgbkbuZLjqkhi&t=967)


&nbsp;

&nbsp;
