# Scheme logic

You have a default scheme, the one that is active on initial page load, and an alternative scheme coded in your stylesheets. The best practice is to associate the active scheme with the user's preferences of 3 possible levels :
1. Operating System (global),
1. Browser application,
1. Website.

&nbsp;

## Light VS Dark
These options are so common that we confuse these options as what scheme is all about. But the scheme feature can also manage accessibility issues like **contrasting colors tones VS harmonious tones of analogous colors**.

> **HSL** (_Hue_, _Saturation_, _Lightness_) color model as reference. Example: `Red text` = `{ color: hsl( 0, 100%, 50%) }`
>
> ![hsl cheatsheet](https://i.imgur.com/9DynsrD.png)

| Design hooks | Light scheme | Dark scheme
| :--- | :--- | :---
| Background color | High **L**ightness% | Low **L**ightness%
| Text color | Black, or Low to Medium **L**ightness% | High **L**ightness%
| UI color palette | High **S**aturation% | Medium to Low **S**aturation%