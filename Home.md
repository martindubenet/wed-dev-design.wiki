# ![wiki tab](https://martindube.net/assets/img/ext/github_wiki-martindubenet_heading--02.svg) Web Dev &amp; Design
> _Welcome to my shared personnal notes. Navigate the **sidebar menu** to find all my precious documents. Search for keywords._
> 
> #### My set of commonly used quote punctuations and other symbols
> * **Single** mathematical quote <kbd title="Mathematical single quote for coding">'</kbd> for coding _<span title="M Dash character">—</span>VS<span title="M Dash character">—</span>_ Literal quote <kbd title="Literal « apostrophe » character">’</kbd>.
> * **Double** mathematical quotes <kbd title="Mathematical double quotes for coding">"…"</kbd> _<span title="M Dash character">—</span>VS<span title="M Dash character">—</span>_ Literal doubles <kbd title="English double quotes punctuation">“…”</kbd> _<span title="M Dash character">—</span>VS<span title="M Dash character">—</span>_ Double latin quotes <kbd title="French and Spanish double quotes punctuation">« … »</kbd>.<br/>
(_Note that French &amp; Spanish requires spaces within quotes_)
> * Radom symbols for navigating to sub-contents <kbd title="Arrow">➥ ➜</kbd>, Figma stuff <kbd title="Figma component icon">❖ ◇ ◰</kbd> and my QA symbols <kbd title="QA, Review">👁️‍🗨️ #</kbd>.
>
> _View more on my complete «&nbsp;[Encoded Characters Cheatsheet](/martindubenet/wed-dev/wiki/Characters-code-cheatsheet-—-En-Fr-Lexicon)&nbsp;» or get my «&nbsp;[Lorem ipsum strings](/martindubenet/contents/wiki/LOREM-IPSUM-%E2%80%A2-Byte-counted-strings)&nbsp;» for fast copy/pasting._

&nbsp;

## Lexicon
&#91;&nbsp; _Design wording_  &nbsp;&#93;&#91;&nbsp; [Front-end development](#front-end-development-keywords) &nbsp;&#93;&#91;&nbsp; [Project management](#project-management-keywords)  &nbsp;&#93;&#91;&nbsp; [Roles wording](#roles-and-ressources-wording)  &nbsp;&#93;


### Design keywords

#### Atomic CSS
This CSS application method uses several highly specific **CSS utility classes**, where each class name modifies a single style property and value. It offers rapid integration and optimal page load performance, but requires more complex maintenance. Unlike classic CSS, where a class name refers to a graphic element encoded in a centralized file, here each element styled by a "utility class" must be modified individually with each style change request, necessitating excellent communication between the designer and the developer regarding what needs to be changed.

#### Atomic Design
This design system consist of (1) _Atoms_, (2) _Molecules_, (3) _Organisms_, (4) _Templates_ and (5) _Pages_ concurrently working together to create effective interface design systems. †Atomic design is not a linear process, but rather a mental model to help us think of our UIs (_User Interfaces_) as both a cohesive whole and a collection of parts at the same time.

#### Data Visualization
A discipline involves designing (static) **infographics** or **interactive charts** out of analysis by [data-driven journalisme (_DDJ_)⌝](https://en.wikipedia.org/wiki/Data_journalism) to emphasis on details that humans can’t see without filtering out a large volume of data. 

#### Design Sprint†
This is a creative methodology inspired by the _Agile Scrum_ approach of breaking down big stories as small doable tasks. _Design Sprint_ on the other end is oriented toward isolating the fondamental problem to solve using ideas that are developed and prototyped as a team within a limited time frame (usually five days).

#### Design System†
Modular collection of reusable components, guided by clear standards, that can be assembled together to build any number of applications.

#### Design Thinking
A holistic and iterative philosophy and approach to creation in order to better define the problem to solve within the context, but not limited to, of a digital project.

#### Pattern Library
Pattern Library, sometime referred to as Style Guide, is a collection of the assets and components you use to build a digital product.

#### Mobile First Rule
On the [2010 Mobile World Congress (00:15)](https://www.mobileworldlive.com/videos/mobile-world-congress-2010-keynote-eric-schmidt-ceo-google/), Eric Schmidt, the CEO of Google put forward that designers should follow the **«_mobile first_» rule** in (web) product design.

This rule is about starting your thinking and wireframing by designing for the more limited and most popular devices, small phone's viewports. Then **gradually enhance** the user's experience (UX) at different break-points by adding variations of models from the most limited device to the most free and interactive devices with (in this case) larger viewports.

#### Progressive Enhancement Rule
Means that when we design a product, first we build a version for the relatively lower browser (like that on a mobile phone). This version includes the most basic functions & features. After that, we tend to the advanced version for a tablet or PC, which is created by adding interactions, more complicated effects, etc. on the basic version for a better [user experience](https://www.mockplus.com/blog/post/user-experience-definition).

#### Slot
A window or frame within a content that contains or includes a duplicated part of content or code (known as _partials_ in .NET, modules, widgets or _content fragment_).

#### Template
A reusable page layout. A matrix for an internet layout. Not to be confused with the [&lt;template&gt;⌝](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) HTML tag.

#### UI
The acronym of «_**User Interface**_» which is the graphical aspect of a digital product.

#### UX
The acronym of «_**User Experience**_» which is the global aspect that the end client perceive when using a (digital, virtual or real) product. This discipline encompasses the _UI_. It is the equivalence of [_Customer Experience_ (CX)⌝](https://en.wikipedia.org/wiki/Customer_experience) but for the internet context.



&nbsp;

<a href="#lexicon" title="Scroll back to top"><img src="https://raw.githubusercontent.com/1idweb/svg-icons/main/icon-ui-box24/symbol_directionTop_box24.svg" /></a>
### Front-end development keywords

#### Angular
A framework developed by Google for building **user interfaces (UI)**.
* **AngularJS** is a JavaScript based framework released in 2010. We can refer to it as «_Angular version 1_».
* **Angular** is a TypeScript based web framework. Launch in 2016 as «_Angular 2+_», contrary to the name may suggest it was a complete make-over of the previous version. This as it’s own UI library, [_Angular Material Design_](/martindubenet/wed-dev-design/wiki/solution-•-Angular-Material-Design), branched from Google’s [_Material Design_ ⌝](https://material.io/design)

#### BEM
A popular naming convention (_nomenclature_) for CSS class names.

#### Cross browser support
More important then the browser's public brand name, front-end developers cares about the **rendering engine** behind the brand. There is 3 major rendering engines out (from less to most popular):
1. **[Gecko engine](https://firefox-source-docs.mozilla.org/overview/gecko.html)**, previously known as NetScape in the previous century, developed by Mozilla for their Firefox browser. It is loosing in popularity but stays important as it follows the W3C requirements to the letter (_compare to Google Chrome who is kind of bullying new rules as standards which reminds me of the Microsoft IE6 era_) and provides a very well featured Web Inspector for developers to work with.
2. **[Webkit engine](https://webkit.org/)**, an open source initiative used by Apple's Safari and it's mobile variant, 
3. **[Blink engine](https://www.chromium.org/blink/)** branched from Webkit for **Chromium** for Google Chrome on all OS and «Google Chrome for Android» (CHA) which is quite heavy to test on non-Windows OS requiring [Android Studio](https://developer.android.com/studio) for Mac workstations.
   * All Google **Chrome** browsers.
   * Microsoft **Edge browsers** for (of course) Windows but also iOS and Android devices.

> _Do not confuse these browser's with **[BrowserStack](https://www.browserstack.com/pricing). The later is NOT a browser**. It is a licenced solution for testing on 20,000+ real devices_ (_as advertise on their website_).

#### CSS (_Cascading Style Sheets_)
A style sheet language used for describing the user interface (UI) of a document written in a markup language such as HTML. The CSS specifications are maintained by the World Wide Web Consortium (W3C).

#### ECMAScript
Officially known as «_ECMAScript 2015_», ECMAScript 6 (ES6) was the second major revision to JavaScript language, much more efficient than its 2009 (_ES5_) predecessor. Relying on an [_object-oriented_ (OOJS)⌝](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_JS) approach it results in faster execution of the scripts, therefor a better user experience (UX).

Since 2015, every month of June a [major ECMAScript version†](https://en.wikipedia.org/wiki/ECMAScript_version_history) is published.

#### Headless CMS
Traditional « CMS » (_Content Management System_) platforms hold content in predefined web templates that blend content presentation with back-end structure. On the other hand, «**headless CMS**» separates the front-end from the back-end and stores content separately. The latter makes it easier to deliver content on various channels.

#### JavaScript
The only scripted language that can be executed on a user’s device. It is universally supported by all browsers on any devices, from computers to mobile phones. JavaScript evolved as frameworks (NodeJS/npm, Angular, React, VueJS, etc…) on which the modern (mobile and web) applications are executed. Alongside HTML and CSS, JavaScript is one of the core technologies of the World Wide Web. (_TypeScript_ is a superset of the JavaScript language)

#### jQuery
Created in 2006, obsolete since ~ 2020, jQuery is a small and feature-rich library that simplify JavaScript coding learning curve. Victim of its success with junior developers it has fallen out of favor with industry professionals. Since [ECMAScript 2015⌝](https://www.w3schools.com/js/js_es6.asp) is supported by modern browsers jQuery usage faded out. Even if jQuery by itself is not obstructive if loaded in a project (as long as it is not used) this library should now be avoided as much as possible for performance concerns.

#### JSON
_JavaScript Object Notation_ (JSON) is an open standard file format and data interchange format that uses human-readable text to store and transmit data objects consisting of name–value pairs and arrays (or other serializable values). It is a system that used standard browser capabilities and provided an abstraction layer for Web developers to create stateful Web applications by holding two Hypertext Transfer Protocol (HTTP) connections open and recycling them before standard browser time-outs if no further data were exchanged.

#### MVC†
The acronym of «_**Modal Viewer Controller**_». This model or “_pattern_” is commonly used by developers for coding modern user interfaces. It provides the fundamental pieces for designing a program and/or a web application using object-oriented programming, since the different models, views, and controllers can be treated as objects and reused within an application. 
_MVC_ was first described way back in 1979, before the "www" era when there was no concept of web applications. The architecture used today for web applications is an adaptation of the original pattern.

#### NodeJS
An application designed to build JavaScript based scalable network applications. It can be executed locally on a developers workstation or remotly on a server via a task manager like _Jenkins_. It is the cornerstone of modern JavaScript libraries and frameworks.

#### ReactJS
A free open-sourced JavaScript framework for building **user interfaces (UI)** components. It is maintained by Facebook and a community of individual developers and companies. React is only concerned with state management and rendering that state to the DOM, so creating React applications usually requires the use of additional libraries for routing, as well as certain client-side functionality.

#### TailWind CSS†
[Tailwind CSS⌝](https://tailwindcss.com/) is an open source CSS framework. The main feature of this library is that, unlike other UI frameworks (like Bootstrap, Vuetify or Material UI) it does not provide a series of predefined classes for elements such as buttons or tables. It is a recommanded choice for big projects where with a dedicated Design Systems.

#### TypeScript
Developed by Google, TypeScript a typed programming language that relies on NodeJS to run a build process that translate it to JavaScript.

#### Tree Shaking
A term commonly used within a JavaScript context to describe the removal of dead code.

#### VueJS
A JavaScript framework developed Evan You in 2013 after he experienced coding with _AngularJS_ for building **user interfaces (UI)**. Known to have a **less steep learning curve** than the other two main JavaScript frameworks (_React_ and _Angular_), Vue is designed from the ground up to be incrementally adoptable. The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects.

#### Vuetify
Vuetify is a _Vue.js_ open-source framework, supported by the Vue community, that helps to create beautiful and responsive user interfaces. It includes a wide variety of customizable and reusable components based on (Google) Material Design System for building modern web and mobile applications.

#### Sass (SCSS)
A preprocessor scripting language for style sheets that requires to be compiled into CSS files to be interpreted by the web browsers.

#### SaaS
« _Software as a Service_ » is a way of delivering software over the internet. This makes it easy to use, update, and scale according to your needs

#### Single-Page Application (_SPA_)
A web application or website that interacts with the user by dynamically rewriting parts of the current page with new data from the web server whithout the user noticing a reload of the entire page. The goal is faster transitions that make a better user experience (UX) by feeling faster therefore more natural.

#### User Insights
Metrics gathered from user interaction

#### Webpack
An open-source JavaScript module bundler based on (and requiring) the _Node_ app. It is used to define rules, plugins, etc…, for a project allowing web developers to use a modular approach for their web application development.



&nbsp;

<a href="#lexicon" title="Scroll back to top"><img src="https://raw.githubusercontent.com/1idweb/svg-icons/main/icon-ui-box24/symbol_directionTop_box24.svg" /></a>
### Project management keywords 

* **Agile** is a software development term that justifies reading [this wikipedia page](https://en.wikipedia.org/wiki/Agile_software_development)
   * **Agile Kanban** : A popular [lean method⌝](https://en.wikipedia.org/wiki/Lean_software_development) used to implement agile and DevOps software development based on a [board view⌝](https://www.atlassian.com/agile/kanban/boards). Work is **pulled as capacity permits**, rather than work being pushed into the process when requested (like _Scrum_). This makes this method more appropriate in a make-over project where a new UX or logic is implemented in an already existing application resulting in an unstable solution during the development process.
   * **Agile Scrum** : A lightweight, iterative and incremental method for developing, delivering, and sustaining complex products. It is designed to break a small team’s work into goals that can be completed within **time-boxed iterations**, called «_Sprints_», no longer than one month and most commonly two weeks where developers democratically assign **poker points** to each task based on its complexity and their own personnal ability to tackle it. Refer to the official [_Glossary of Scrum Terms_ available on Scrum.org⌝](https://www.scrum.org/resources/scrum-glossary) for more info.
* **Microservice** : A microservices architecture splits an application into a series of independently deployable services that communicate through APIs.
* **MVP** : Acronym for «_Minimum Viable Product_».
* **SaaS** : «_Software As A Service_» is a software licensing and delivery model in which software is licensed on a subscription basis and is centrally hosted. _SaaS_ is also known as _on-demand software_, _web-based software_, _web-hosted software_ or simply **_Webapp_**.

#### MVP (_Minimum Viable Product_)
A rudimentary version of a product with just enough features to be usable by early customers, in order to test its market viability and collect feedback.



&nbsp;

<a href="#lexicon" title="Scroll back to top"><img src="https://raw.githubusercontent.com/1idweb/svg-icons/main/icon-ui-box24/symbol_directionTop_box24.svg" /></a>
### Roles and ressources wording

Common work flow examples

See every arrows <kbd>➥</kbd> below as nodes of communication where ideas and comments are exchange. The more you have, the better the end product gets.

1. Full design and development cycle
   > (1)&nbsp;Owner 
➥&nbsp;(2)&nbsp;User Insights Analytics  
➥&nbsp;(3)&nbsp;Information Architect 
➥&nbsp;(4)&nbsp;Analyst-Programmer
➥&nbsp;(5)&nbsp;UX 
➥&nbsp;(6)&nbsp;Back-end dev 
➥&nbsp;(7)&nbsp;Copywriter 
➥&nbsp;(8)&nbsp;UI design 
➥&nbsp;(9)&nbsp;Front-end dev 
➥&nbsp;(10)&nbsp;Webmaster 
➥&nbsp;(11)&nbsp;🟢.www
1. Development cycle
   > _Excluding design_<br/>
   > (1)&nbsp;Owner 
➥&nbsp;(2)&nbsp;Information Architect  
➥&nbsp;(3)&nbsp;Analyst-Programmer 
➥&nbsp;(4)&nbsp;UX 
➥&nbsp;(5)&nbsp;Back-end Developer 
➥&nbsp;(6)&nbsp;Front-end Developer
➥&nbsp;(7)&nbsp;Webmaster 
➥&nbsp;(8)&nbsp;🟢.www
1. Design cycle
   > _Simplified development_<br/>
   > (1)&nbsp;Owner 
➥&nbsp;(2)&nbsp;Information Architect 
➥&nbsp;(3)&nbsp;Copywriter 
➥&nbsp;(4)&nbsp;UX 
➥&nbsp;(5)&nbsp;Copywriter 
➥&nbsp;(6)&nbsp;UI Designer 
➥&nbsp;(7)&nbsp;Integrator 
➥&nbsp;(8)&nbsp;Webmaster 
➥&nbsp;(9)&nbsp;🟢.www
1. Small business Wordpress
   > _For comparaison purpose_<br/> 
   > (1)&nbsp;Owner 
➥&nbsp;(2)&nbsp;Theme Designer 
➥&nbsp;(3)&nbsp;Webmaster 
➥&nbsp;(4)&nbsp;🟢.www

#### Designer
A creative role mastering visual communications to better render contents to users. With the ability to capture and digest people’s desires and style trends, they tends to be sociable individuals.

* **Design Engineer** bridges the gap between design and development by writing the actual code (HTML, CSS, JavaScript) to bring those visuals and user experiences to life in a functional product. While UX and UI design roles primarily work in prototyping tools to define how a feature looks and feels, a design engineer ensures that the interface is technically feasible, performant, and perfectly implemented on the screen.
* **UX Designer** is an ergonomic and/or cognitive science specialist that layouts how a user is expected to navigate within an entire web site or application. After validating with front-end dev team lead they usually render grayed out mockups with specifications and requirements for developpers. They tends to be rational cartesian minded designers.
* **UI Designer** is a graphic designer for the web. They know design trends and use them to render layouts that are pleasent for the users. They create mood-boards, icons, SVG images, decide the proper fonts and apply color themes and graphical styles to images.
* **Animation designer**, or **Motion designer**, is a niche that sites between UX and UI. They used to be about [Flash ActionScript⌝](https://fr.wikipedia.org/wiki/ActionScript) specialists but since mobiles devices killed that technologie their expertise evolved to ecmascript (JavaScript) for rendering animated SVG images across all devices and browsers

#### Developer
A _web developer_ is mastering scripted languages for developing coded solutions and managing datas issues. All developper’s scripts are subject to unitary testing for solution stability. Algorithms been the backbone of all scripts, _web developers_ tends to be cartesian minded people.

* **Back-end Developer** masters scripting languages for/from database that gets **executed on a server** (_back-end_). Languages like .Net, Java, PHP, Python or Perl among others.
* **Front-end Developer** is above all a «_developper_». As so he also masters scripting languages but the ones that **rendered by the servers** (_front-end_), frameworks like among others NodeJS/npm, Angular, React or VueJS, that executes on the users devices.

#### Information Architect (_Info.Arch./IA_)
An analytic person that first digest owner’s (customers and/or product owners) needs then goes through all contents to regroup them. From there they validate the value of those contents with **metrics📊** from Search Engin Specialists [(_SEO_) specialists⌝](https://en.wikipedia.org/wiki/Search_engine_optimization) and _UX Designers_. Usually, if the owner has not done it yet, they define **user personas** that helps the design team and copywriter to visualize their customers and their needs.

#### Integrator (_web integrator_)
Person that translate UI mockups in HTML markup for the web browsers. They are W3C accessibility ([_WCAG_ ⌝](https://www.w3.org/WAI/standards-guidelines/wcag/)) and organic SEO specialist. They master HTML, CSS/Sass for responsive layout accros different devices screens, SVG image coding, and use JavaScript for UI (jQuery) but rely on a Front-end devs to set-up JavaScript frameworks for them to use in a solution. Their JavaScript lines do NOT pass by unitary testing as long as it does not put the solution stability on jeopardy.

### Typographical coding conventions

| type | space rule | cases | _an example_
| :--- | :--- | :--- | :---
| **chamelCase** | No white spaces | **First letter is lowercase**, the following words starts by uppercases. | `anExample`
| **PascalCase** | No white spaces | All words starts with **uppercases**, including the first letter.<br />_Standard nomenclature for server side file names._ | `AnExample`
| **kebab-case** | White spaces are replaced by **hyphens** (`-`) | All lowercases.<br />_Standard nomenclature for (CSS) class names and (SEO) metas._ | `an-example`
| **snake_case** | White spaces are replaced by **underscores** (`_`) | All lowercases.<br />_Not recommanded in URLs and SEO metas because search engine bots concatenate words separated by underscores._ | `an_example`

https://raw.githubusercontent.com/1idweb/svg-icons/main/

&nbsp;

<a href="#lexicon"><img src="https://raw.githubusercontent.com/1idweb/svg-icons/main/icon-ui-box24/symbol_directionTop_box24.svg" /></a>
## Other documents and ressources

* http://1idweb.com/doc/cheatsheet/

#### `D3.js` library for data vizualisation
 
* [Learning `#datavis` with the community](http://biovisualize.github.io/try-datavis-now/_book/chapter-1/learning-datavis.html)
* [`#datavis` technologies](http://biovisualize.github.io/try-datavis-now/_book/chapter-2/web-technologies.html)
* [D3 design philosophy](http://biovisualize.github.io/try-datavis-now/_book/chapter-3/)

> † : _This definition was copy/pasted from Wikipedia_
