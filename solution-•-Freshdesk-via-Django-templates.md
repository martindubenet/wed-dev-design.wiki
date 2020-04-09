The [**Freshdesk**](https://freshdesk.com/) webapp, a product developed by [Freshworks.com](https://www.freshworks.com/), is a solution coded in Django that offers an all in one dashboard from where you can set-up the required features, load/edit a theme and populate content.

> « _Freshdesk is to **Online Support Website** what Wordpress.com for Bloging_ »

<p>&nbsp;</p>

# Customizing a theme

* [FreshThemes Guide](https://support.freshdesk.com/support/solutions/71599)

## Responsive breakpoints

The 4 following class CSS exist within the solution, as a mandatory stylesheet from the app itself. You can find them in **[portal_utils-*.css](https://assets10.freshdesk.com/assets/cdn/portal_utils-1a0b7ed3c7bf3359f3e5a5916af1ddd5.css)**.

Reference | Media queries | Class CSS<br>`display:`&nbsp;✅`block`&nbsp;VS&nbsp;❌`none`
--- | --- | ---
**Desktop** (default) | @media screen {…} | .hide-desktop❌<br>.hide-tablet❌<br>.hide-in-mobile✅<br>.show-in-mobile❌
**Laptop** | `@media screen and (max-width: 75em){…}` <br>Viewport ≤ **75em**/~1200px | .hide-desktop❌<br>.hide-tablet❌<br>.hide-in-mobile✅<br>.show-in-mobile❌
**Tablet** (horizontal) | `@include at-breakpoint($media-mobile-tablet){…}` <br>Viewport ≤ **60em**/~960px | .hide-desktop✅<br>.hide-tablet❌<br>.hide-in-mobile✅<br>.show-in-mobile❌
**Tablet** (vertical) | `@media screen and (max-width: 45em){…}` <br>Viewport ≤ **45em**/~720px | .hide-desktop✅<br>.hide-tablet✅<br>.hide-in-mobile❌<br>.show-in-mobile✅
**Smartphone** | `@include at-breakpoint($media-mobile){…}` <br>Viewport **30em**/~480px | .hide-desktop✅<br>.hide-tablet✅<br>.hide-in-mobile❌<br>.show-in-mobile✅

## [Multilingual portal](https://support.freshdesk.com/support/solutions/articles/221416-multilingual-portal)

### Lang switcher

In the portal, users will have an option to switch between the supported languages by using the language switcher `{{ portal | language_list }}`.

### Lang conditinal option

> _I tried the simpler_ `{% else %}` _for English but it appered buggy in some situation._

```
{% if portal.current_language.code == 'fr' %}
    Langue de Molière
{% elsif portal.current_language.code == 'en' %}
    Checkspear language
{% endif %}
```

## Portal customization options

### Tab 1: « [_Color and Font_](https://support.freshdesk.com/support/solutions/articles/65024-palettes-and-hex-codes) »

![« Color and Font » window](https://i.imgur.com/DGLzkBD.png)[+](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/40258270/original/2YBIG6dwWORQUgBy5XIXMCrvSjYGlzXrhg.png?1534395632)

### Tab 2: « [_Stylesheet_](https://support.freshdesk.com/support/solutions/articles/65025-custom-style-magic) »

This available for us to customize is a [**SASS.scss**](https://github.com/martindubenet/wed-dev/wiki/css-%E2%80%A2-SASS.scss-preprocessor) file that is `@import` within the app's `theme.css` file.

```
/support/theme.css?v=*******
```

> _At the moment it does NOT look like the «_ Color and Font _» values are available for us to use within this SCSS stylesheet. I do know a few mixins and breakpoints variables and values._

mixin + variable | value
:---: | ---
`@include at-breakpoint( $media-mobile )` | @media screen and (min-width: 30em; )
`@include at-breakpoint( $media-mobile-tablet )` | @media screen and (min-width: 60em; )
`@include border-radius()` | *-border-radius: …;<br>border-radius: …;
`@include box-shadow()` | *-box-shadow: …;<br>box-shadow: …;
`@include transition-duration()`<br>in conjonction with<br>`@include transition-property()` | transition-duration: …;<br>transition-property: …;

#### Custom variables 

I propose this set of custom vars to replicate « _Color and Font_ » values within our stylesheet.

form labels | scss variables
--- | ---
$portal-bgColor__body | Background-color: **Body**
$portal-bgColor__header | Background-color: **Header**
$portal-bgColor__footer | Background-color: **Footer**
$portal-bgColor__help | Background-color: **Help&nbsp;center**
$portal-tabColor__bg | Tab colors: **Background**
$portal-tabColor__active | Tab colors: **Active&nbsp;tab**
$portal-fontFamily__base | Portal fonts: **Base&nbsp;font**
$portal-fontFamily__heading | Portal fonts: **Heading&nbsp;font**
$portal-fontColor__base | Portal fonts: **Base&nbsp;color**
$portal-fontColor__heading | Portal fonts: **Heading&nbsp;color**
$portal-linkColor__base | Link color: **Link&nbsp;text**
$portal-linkColor__hover | Link color: **Link&nbsp;text&nbsp;hover**
$portal-accentColor__heading | Form element: **Heading divider and input focus glow**
$portal-btnColor__primary | Form element: **Primary action button**
$portal-btnColor__secondary | Form element: **Secondary action button**

### Tab 3: « [_Layout and pages_](https://support.freshdesk.com/support/solutions/articles/65026-omg-layout-customization) »

#### Portal layout (slots)

* Head
* Header
* Footer
* Page layout (_main template_)

#### Portal pages (templates)

* _General pages_
  * Portal home
  * New user signup
  * Login page
  * Search results
* _Solutions_
  * Solutions home
  * Article list
  * Article view
  * Solution category home
* _Discussions_
  * Discussions home
  * Discussion category home
  * Topic list
  * My Topics
  * Topic view
  * New topic
* _Tickets_
  * New ticket
  * Tickets list
  * Ticket details

<p>&nbsp;</p>

# Developing a theme

* [Freshdesk SDK](https://developers.freshdesk.com/docs/freshdesk-sdk/)