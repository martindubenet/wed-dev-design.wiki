The [**Freshdesk**](https://freshdesk.com/) webapp, a product developed by [Freshworks.com](https://www.freshworks.com/), is a solution coded in Django that offers an all in one dashboard from where you can set-up the required features, load/edit a theme and populate content.

> « _Freshdesk is to **Online Support Website** what Wordpress.com for Bloging_ »

<p>&nbsp;</p>

# Customizing a theme

* [FreshThemes Guide](https://support.freshdesk.com/support/solutions/71599)

## [Multilingual portal](https://support.freshdesk.com/support/solutions/articles/221416-multilingual-portal)

### Lang switcher

In the portal, users will have an option to switch between the supported languages by using the language switcher `{{ portal | language_list }}`.

### Lang conditinal option

```
{% if portal.current_language.code == "en" %}
    Checkspear language
{% elsif portal.current_language.code == "fr" %}
    Langue de Molière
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

| mixin / variable | value |
| --- | --- |
| `@include at-breakpoint( $media-mobile )` | @media screen and (min-width: 30em; ) |
| `@include at-breakpoint( $media-mobile-tablet )` | @media screen and (min-width: 45em; ) |
| `@include border-radius()` |  |
| `@include box-shadow()` |  |
| `@include transition-duration()` |  |
| `@include transition-property()` |  |

#### Custom variables 

I propose this set of custom vars to replicate « _Color and Font_ » values within our stylesheet.

| form labels | scss variables |
| --- | --- |
| $portal-bgColor__body | Background-color: **Body** |
| $portal-bgColor__header | Background-color: **Header** |
| $portal-bgColor__footer | Background-color: **Footer** |
| $portal-bgColor__help | Background-color: **Help&nbsp;center** |
| $portal-tabColor__bg | Tab colors: **Background** |
| $portal-tabColor__active | Tab colors: **Active&nbsp;tab** |
| $portal-fontFamily__base | Portal fonts: **Base&nbsp;font** |
| $portal-fontFamily__heading | Portal fonts: **Heading&nbsp;font** |
| $portal-fontColor__base | Portal fonts: **Base&nbsp;color** |
| $portal-fontColor__heading | Portal fonts: **Heading&nbsp;color** |
| $portal-linkColor__base | Link color: **Link&nbsp;text** |
| $portal-linkColor__hover | Link color: **Link&nbsp;text&nbsp;hover** |
| $portal-accentColor__heading | Form element: **Heading divider and input focus glow** |
| $portal-btnColor__primary | Form element: **Primary action button** |
| $portal-btnColor__secondary | Form element: **Secondary action button** |

### Tab 3: « [_Layout and pages_](https://support.freshdesk.com/support/solutions/articles/65026-omg-layout-customization) »

#### Portal layout (slots)

* Head
* Header
* Footer
* Page layout (_global template_)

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