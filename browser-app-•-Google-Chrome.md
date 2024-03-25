* `C:\Program Files (x86)\Google\Chrome\Application\` **chrome.exe**
* URL to password settings : `chrome://settings/passwords`

## Using Chrome

### Force Chrome to show `http` and `www.` in the adress bar

1. Open a new tab,
1. Paste this shortcut in the adress bar : `chrome://flags/#omnibox-ui-hide-steady-state-url-scheme-and-subdomains`
1. In the paragraph titled « _**Omnibox UI Sometimes Hide Steady-State URL Subdomains Beyond Registrable Domain**_ »,
   * Set the option to « `Disabled` ».

## Chrome Web Inspector

> Windows: `[Ctrl]+[Shift]+[c]`<br/>
>  macOS: `[Cmd]+[Option]+[c]`

### Google Developers Tips
* [Inspecting and Debuging CSS Flexbox Layouts](https://developer.chrome.com/docs/devtools/css/flexbox/ )
   > [youtube](https://youtu.be/J5n2aS37rpE)

Use «**_Chrome DevTools_**», ounce the Web Inspector window is opened, for
* [Run commands in the «**_Command Menu_**»](https://developer.chrome.com/docs/devtools/command-menu/)
   > Windows: `[Ctrl]+[Shift]+[p]`<br/>
   >  macOS: `[Cmd]+[Option]+[p]`
   * [Disable Javascript](https://developer.chrome.com/docs/devtools/javascript/disable/)
      > Start typing `javascript`, select « **_Disable JavaScript_** », and then press <kbd>Enter</kbd> to run the command.

### Use the built-in **Accessibility audits** in Chrome DevTools
1. **_Lighthouse_** audits panel,
1. **_Elements_** panel contains accessibility debugging tools.


### Simulate mobile devices with _Device Mode_

1. **[Viewport](https://developer.chrome.com/docs/devtools/device-mode/#viewport) :** Test responsiveness of the layout on different viewport dimensions
1. **[Set device pixel ratio](https://developer.chrome.com/docs/devtools/device-mode/#dpr) :** DPR is the ratio between physical pixels on the hardware screen and logical (CSS) pixels.

### Inspect @media print

[Force Chrome DevTools Into Print Preview Mode (CSS Print Media Type)](https://developers.google.com/web/tools/chrome-devtools/css/print-preview)

### Clear Chrome datas for developers

#### Clear applications tokens

This is important for developers that works on webapps. If you have too much tokens in your browser's memory some applications will stop working properly.

![How to clear applications token in Google Chrome](https://i.imgur.com/mGWev9g.png)


&nbsp;

## Recommended Extensions

> https://chrome.google.com/webstore/category/extensions

1. [_aXe_ DevTools](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd) web accessibility testing. Follow this [tutorial on how to use it](https://youtu.be/jC_7NnRdYb0)
1. [All in one web searcher](https://chrome.google.com/webstore/detail/all-in-one-web-searcher/enofjgiadilpmldfknojklfjbeaooiap)
1. [Alt CSS](https://chrome.google.com/webstore/detail/alt-css/deaodobjfcolfhkecnnghdclnlmfjdje?hl=en)
1. [Bit.ly](https://chrome.google.com/webstore/detail/bitly-powerful-short-link/iabeihobmhlgpkcgjiloemdbofjbdcic) : URL shortener
1. [Bit Warden](https://bitwarden.com/download/) password manager.
1. [Bitbucket Server Extension](https://chrome.google.com/webstore/detail/bitbucket-server-extensio/hlagecmhpppmpfdifmigdglnhcpnohib)
1. [Clear Cache](https://chrome.google.com/webstore/detail/clear-cache/cppjkneekbjaeellbfkmgnhonkkjfpdn?hl=en)
1. [Color Zilla](https://chrome.google.com/webstore/detail/colorzilla/bhlhnicpbhignbdhedgjhgdocnmhomnp?hl=fr) color picker
1. [Google Maps API Checker](https://chrome.google.com/webstore/detail/google-maps-api-checker/mlikepnkghhlnkgeejmlkfeheihlehne?hl=en)
1. [Google Translate](https://chrome.google.com/webstore/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb?hl=en)
1. [IE Tab](https://chrome.google.com/webstore/detail/ie-tab/hehijbfgiekmjfkfjpbkbammjbdenadd?hl=fr)
1. [LastPass free password manager](https://chrome.google.com/webstore/detail/lastpass-free-password-ma/hdokiejnpimakedhajhdlcegeplioahd)
1. [Let’s Get Color Blind](https://chrome.google.com/webstore/detail/lets-get-color-blind/bkdgdianpkfahpkmphgehigalpighjck)
1. [LingvaNex translator](https://chrome.google.com/webstore/detail/lingvanex-translator-and/kdamfjkjgaidaigdfelkpgdnbigclccc)
1. [JSON Viewer Pro](https://chrome.google.com/webstore/detail/json-viewer-pro/eifflpmocdbdmepbjaopkkhbfmdgijcc/)
1. [Markdown Viewer](https://chrome.google.com/webstore/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk/)
1. [META SEO Inspector](https://chrome.google.com/webstore/detail/meta-seo-inspector/ibkclpciafdglkjkcibmohobjkcfkaef?hl=en)
1. [Page Ruler](https://chrome.google.com/webstore/detail/page-ruler/jcbmcnpepaddcedmjdcmhbekjhbfnlff?hl=en)
1. ~[Page Ruler Redux](https://chrome.google.com/webstore/detail/page-ruler-redux/giejhjebcalaheckengmchjekofhhmal)~ _got banned by Google_
1. [Office Online](https://chrome.google.com/webstore/detail/office-online/ndjpnladcallmjemlbaebfadecfhkepb?hl=en)
1. [React Developper Tools](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
1. [Session Buddy](https://chrome.google.com/webstore/detail/session-buddy/edacconmaakjimmfgnblocblbcdcpbko?hl=en) saves tabs
1. [SVG Crowbar](http://nytimes.github.io/svg-crowbar/) is a Chrome-specific bookmarklet that extracts SVG nodes and accompanying styles from an HTML document and downloads them as an SVG file.
1. [Vue.js devtools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
1. [WAVE Evaluation Tool](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh/) for accessibility check.
1. [Web Developper](https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm?hl=en)
1. [WPSniffer - Wordpress Theme Sniffer](https://chrome.google.com/webstore/detail/wpsniffer-wordpress-theme/kihhefcbenhkjgjhchanjfhhflaojldn?hl=en)
1. [XML Tree](https://chrome.google.com/webstore/detail/xml-tree/gbammbheopgpmaagmckhpjbfgdfkpadb?hl=en)

### Screenshot extensions

1. [Awesome Screenshot](https://chrome.google.com/webstore/detail/awesome-screenshot-screen/nlipoenfbbikpbjkfpfillcgkoblgpmj?hl=en-US&utm_source=chrome-ntp-launcher)
1. [Fireshot](https://chrome.google.com/webstore/detail/take-webpage-screenshots/mcbpblocgmgfnpjjppndjkmgjaogfceg?hl=en) : Options > Nomenclature model: `%y%m%d_%Hh%M • %t • %S`



## Chrome Canary

If you want to use 2 second browser for whatever purpose and your a fan of **Google Chrome** why not adding a second Chrome browser on your station!? ;)
This browser is dedicated to developpers. It is kind of a _BETA_ software for what's comming to the default Chrome. The only cons is that is may be unstable. If that occurs, just close and restart it.

* <https://www.google.com/chrome/browser/canary.html>