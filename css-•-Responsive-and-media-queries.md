## Media queries

### CSS properties

1. [`min-resolution`](https://developer.mozilla.org/en-US/docs/Web/CSS/resolution) is the official W3C approved property that rely on **dpi** values.
1. [`-webkit-min-device-pixel-ratio`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/-webkit-device-pixel-ratio) is a non-standard property for both **Google Chrome** and **Apple Safari** (mobile and regular) browsers. It rely on absolute values.
1. [`orientation`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation) is usefull for mobile devices (only), allowing to fix granular layout issues. Options are either `portrait` or `landscape`.

```
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) { 
    /* 4K/UHD/Retina specific stuff here */
}
```

#### TVs, mobiles and computer screens

| Device | Resolution | Viewport (px) | DPI | Pixel ratio
| :---: | :---: | :---: | :---: | :---:
| [16in Macbook Pro](https://yesviz.com/devices/macbookpro-16-2019/#dp) | 3072px x 1920px | 1536 | 2.26
| iMac Pro | 5K | - | - | -
| [Pixel 2](https://www.webmobilefirst.com/en/devices/google-pixel-2/) | 4K | 412 x 732 | - | 2.625
| UHD TVs | 4K | 3840 x 2160 | - | -
| HDTV | 1080i | 1920 x 1080 | 72dpi | -
| HDTV | 720p | 1280 x 720 | 72dpi | -
| Standard | 480p | 640 x 480 | 72dpi | -


