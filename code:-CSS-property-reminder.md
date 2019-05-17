Cause I keep on forgetting cool (basic and fancy) CSS features as years pass by...

## CSS usefull links

### At media queries

```
@media only screen and (max-width: 575px) { … }
@media screen (min-width: 576px) { … }
// 
@media speech { … }
@media screen { 
    .media-screen { display: block; }
    .media-print { display: none; }
}
@media print { 
    .media-screen { display: none; }
    .media-print { display: block; }
}
```
* https://developer.mozilla.org/fr/docs/Web/CSS/@media
* https://www.w3schools.com/cssref/css3_pr_mediaquery.asp
* https://css-tricks.com/snippets/css/media-queries-for-standard-devices/
* https://www.emailonacid.com/blog/article/email-development/emailology_media_queries_demystified_min-width_and_max-width/

#### At media Speech

* https://css-tricks.com/lets-talk-speech-css/
* https://developers.google.com/web/updates/2014/01/Web-apps-that-talk-Introduction-to-the-Speech-Synthesis-API
* https://cloud.google.com/speech-to-text/docs/best-practices

### At root

```
@at-root #{&} { … }
```
* https://sass-lang.com/documentation/at-rules/at-root

### Shadow

* https://css-tricks.com/snippets/css/css-box-shadow/

### Shapes

```
.css-triangle-up {
    width: 0;
    height: 0;
    border: 0 solid transparent;
    border-left-width: 50px;
    border-right-width: 50px;
    border-bottom-width: 100px;
    border-bottom-color: red;
}
```
* https://css-tricks.com/the-shapes-of-css/

