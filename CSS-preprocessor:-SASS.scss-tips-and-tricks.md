# Tips and Tricks

## `At Root`

« @at-root » to combine a unique class to different HTML tags at the same time.

### Distinctive HTML tags examples

**SCSS vs CSS**

    .thisClass {                          .thisClass {
        background: gray;                      background: gray;
        //                                }
        @at-root a#{&} {                  a.thisClass { 
            background: blue;                  background: blue;
        }                                 }
        @at-root div#{&} {                div.thisClass {
            background: black;                 background: black;
        }                                 }
    }

### Different contexts

**SCSS vs CSS**

    a {                                   a {
        text-decoration: underline;           text-decoration: underline;
        //                                }
        @at-root header #{&},             header a,
        @at-root footer #{&},             footer a,
        @at-root .teaser #{&} {           .teaser a {
            text-decoration: none;            text-decoration: none;
        }                                 }
    }
