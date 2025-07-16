# Scheme logic

You have a default scheme, the one that is active on initial page load, and an alternative scheme coded in your stylesheets. The best practice is to associate the active scheme with the user's preferences of 3 possible levels.

Scheme preferences by priority:
1. Website (_local_),
1. Browser application,
1. Operating System (_global_).

&nbsp;

## Light VS Dark
These options are so common that we confuse these options as what scheme is all about. But the scheme feature can also manage accessibility issues like **contrasting colors tones VS harmonious tones of analogous colors**.

Common design practice is to combine « **_Color palette_** » and « **_Accessibility contrast_** » requirements to reduce the options to the common **Light VS Dark scheme**.

> | Design hooks | Light contrasted scheme | Dark analogous scheme
> | :--- | :--- | :---
> | Background color | High **L**ightness% | Low-to-Medium **L**ightness%
> | Text color | Black, or Low-to-Medium **L**ightness% | High **L**ightness%
> | UI color palette | High **S**aturation% | Medium-to-Low **S**aturation%
>
> **HSL** (_**H**ue_, _**S**aturation%_, _**L**ightness%_) color model as reference. Example: `Red text` = `{ color: hsl( 0, 100%, 50%) }`
>
> ![hsl cheatsheet](https://i.imgur.com/9DynsrD.png)

### Contrast ≠ Accessibility

> **_Too much contrast is like not enough!_** It is important to be aware that a choice of color that is too contrasting, creating a visual stress, is not automatically desired by people living with visual impairment.
>
> For example the people living with the « [Meares-Irlen Syndrome](https://en.wikipedia.org/wiki/Irlen_syndrome) » experience headaches and discomfort when looking at interfaces with too much color contrast.

| Visual impair illness  | Accessibility requirement | Ilness description
| :--- | :--- | :---
| Cataracts | High contrast | _Can cause blurred or hazy vision, making text difficult to distinguish from the background. High contrast is especially important for advanced cataracts_
| Diabetic Retinopathy | High contrast | _Damages blood vessels in the retina, affecting overall vision clarity and contrast_
| Glaucoma | High contrast | _Can lead to peripheral vision loss and reduced contrast sensitivity_
| Irlen Syndrome | <mark>Low contrast</mark> | _Experience headaches and discomfort when looking at interfaces with too much color contrast_
| Macular Degeneration | High contrast | _Affects central vision, making it hard to detect fine details and subtle contrasts_
| Retinitis Pigmentosa<br />Stargardt Disease | High contrast | _Inherited retinal disorders that can cause reduced contrast sensitivity_

&nbsp;

## CSS media query `prefers-color-scheme`


### Schemed favicons

For your browser's tab icon to keep readability on any scheme user's have set you can integrate `media` attribute on the `<link rel="icon" href="…" />`
```html
<head>
  …
  <link rel="icon" media="(prefers-color-scheme: dark)" href="/img/logo/favicon-dark.icon" />
  <link rel="icon" media="(prefers-color-scheme: light)" href="/img/logo/favicon-light.icon" />
</head>
```