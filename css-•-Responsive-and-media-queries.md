## Media queries

### CSS properties

1. `min-width`/`max-width` is the basic media query to use. It gets the job done.
1. [`min-resolution`](https://developer.mozilla.org/en-US/docs/Web/CSS/resolution) is the official W3C approved property that rely on **dpi** values.
1. [`-webkit-min-device-pixel-ratio`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/-webkit-device-pixel-ratio) is a non-standard property for both **Google Chrome** and **Apple Safari** (mobile and regular) browsers. It rely on absolute values.
1. [`orientation`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) is usefull for mobile devices (only), allowing to fix granular layout issues. Options are either `portrait` or `landscape`.

```
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) { 
    /* 4K/UHD/Retina specific stuff here */
}
```

#### TVs, mobiles and computer screens

As of the this [Screen Resolutions Market Share](https://www.w3counter.com/globalstats.php) the 

| Device | Resolution (width) | Browser viewport (px) | [DPI](https://en.wikipedia.org/wiki/Pixel_density#Calculation_of_monitor_PPI) | Pixel ratio
| :--- | :---: | :---: | :---: | :---:
| UHD 8K | 7680×4320
| Apple Pro XDR Display | Retina 6K |
| 27in UHD 4K monitor | 4K | 1860 |-| 2
| [16in Macbook Pro](https://yesviz.com/devices/macbookpro-16-2019/#dp) | 3072px | 1536 |-| 2.26
| iMac Pro | 5K / UHD+ |-|-|-
| iPad Air 4 (2020) | 5K |-|-|-
| iPhone 12 | Retina | 428 x 926 |-|-
| iPhone 12 Mini | Retina | 428 x 926 |-|-
| iPhone 12 Pro Max | Retina | 428 x 926 |-|-
| [Pixel 2](https://www.webmobilefirst.com/en/devices/google-pixel-2/) | 4K | 412 x 732 |-| 2.625

> For displaying contents **within web browsers** we rely ONLY on the viewport values. Not the [physical screen resolution of the device itself](https://en.wikipedia.org/wiki/Computer_display_standard).

| Screens | Resolution | Device viewport | [DPI](https://en.wikipedia.org/wiki/Pixel_density#Calculation_of_monitor_PPI) | Pixel ratio
| :--- | :---: | :---: | :---: | :---:
| UHD | 4K | 3840 x 2160 |-|-
| UHD Blu-ray | Ultra-Wide 4K | 3840×1600 |-|-
| HDTV | 1080i | 1920 x 1080 | 72dpi |-
| HDTV | 720p | 1280 x 720 | 72dpi |-
| Standard | 480p | 640 x 480 | 72dpi |-


