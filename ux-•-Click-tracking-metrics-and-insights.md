# Click tracking metrics and insights for better User Experience

## Type of datas that helps to achieve better UX :

1. Visited sections,
1. Navigation path ounce logged in,
1. Used features (components),
1. **⏳** Time gap between clicks can indicate confusion in the UI about what action to choose,
1. &nbsp; **↶** « _Back to previous view_ » actions can indicate a miss understood _Call-To-Action_ (CTA).

## Basic usage

These services are sometimes free, keeping the ROI features under a paid wall.

1. Import API and integrate basic account metas the the `<head>` of your SaaS webapp,
1. Wait a few weeks to gatter datas from your users,
1. Analyze datas examples.

## Service provider

### [Google Tag Manager](https://tagmanager.google.com/)
_GTM_ is an API that allows you to inject Scripts within you web solution. It provides **a unique slot, an open tunnel** in your webapp’s `<header>` HTML tag for marketings ressources to inject their metas independently from your development cycle. But it can also be used to inject other API maximizing the loading speed by reducing the quantity of HTTP request to a single.

> _**GTM**_ is not the same as _Google Analytics_, _GTM_ does not provides insights by itself. It is only a tunnel for _GA_ to get to your code base.

### Tools to gather metrics from your interfaces

| Product | My review | Pros | Cons
| :--- | :---: | :--- |  :---
| [**Google Analytics**](https://marketingplatform.google.com/about/analytics/) | ★★☆ | Powerfull. Google is always generous when you give it your datas. | If your webapp contains **sensitive data** from your customers Google will fetch it.
| [**Pendo.io**](http://pendo.io/) | ★★★ | Free version is generous in features | Free version is limited in user accounts.
| [**Heap.io**](https://www.heap.io/) | ?
| [**Amplitude.com**](https://amplitude.com/) | ?


## Tutorials

### UX Research

1. [_When to Use Which UX Research Method_](https://www.youtube.com/watch?v=OtUWbsvCujM) — Youtube/NNgroup
1. [_Creating a UX Research Plan_](https://www.youtube.com/watch?v=VKl8X16GoiY) — Youtube/2022 - Sarah Gibbsons, chief designer at NNgroup
1. [_UX Research Cheat Sheet_](https://www.youtube.com/watch?v=7_sFVYfatXY) — Youtube/2020 - Sarah Gibbsons, chief designer at NNgroup
1. Playlist [_The 10 Usability Heuristics_](https://www.youtube.com/playlist?list=PLJOFJ3Ok_iduObD_9dHwiYp804oZwpHze) — Youtube/NNgroup

#### UX Reasearch Cheat Sheet
> Source: [Susan Farrell - NNgroup](https://www.nngroup.com/articles/ux-research-cheat-sheet/) 2017 Feb. 12

##### [UX activities in product and service design cycle](https://ibb.co/C1TcPKB)

| Stages | Methods
| :--- | :--- |
| **Discover** | _In addition to our stakeholders determining what future success metrics to look for, here are 5 methods to utilize to get to identify the issues:_<br/>✱ Field study ✱ Diary study ✱ User interview ✱ Stakeholder interview ✱ Requirements & constraints gathering.
| **Explore** | _Understand the problem and how you can satisfy the user is the goal at this point. Common methods to understand how your users are grouping content:_<br/>✱ Competitive analysis ✱ Design review ✱ Persona building ✱ Task analysis ✱ Journey mapping ✱ Prototype feedback & testing (clickable or paper prototypes) ✱ Write user stories ✱ Card sorting.
| **Test** | _On-going strategic activities can help you get ahead of future problems. Be transparent about the good/bad news with your stakeholders and coworkers regarding how testing is going will help creating open discussions in your group._<br/>✱ Qualitative usability testing (in-person or remote) ✱ Benchmark testing ✱ Accessibility evaluation.
| **Listen** | _Listen throughout the research helps understanding new problems that have arisen and (re)direct future efforts._<br/>✱ Survey ✱ Analytics review ✱ Search-log analysis ✱ Usability-bug review ✱ Frequently-asked-questions (FAQ) review.


## Lexicon

* **Attrition Rate :** Customer attrition rate measures customer loss as a percentage of the total customer base.
   > _Calculate customer attrition rate by taking the number of lost customers in a specific time period and dividing it by the total number of customers at the beginning of the period._
* **Churn Rate**  is a KPI used to measure customer attrition.
   > _Calculate churn rate by dividing the number of customers lost during the given time period by the number of customers at the beginning of the given time period, then multiplying that figure by 100 to get a percentage. Sum the churn rates: Add up all the churn rates you've calculated for each period._
* **Core Events** signifies a visitor's meaningful engagement with your app. This could range from actions like following or sharing, to viewing vital pages, or completing significant workflows with actions like saving or publishing. Using these features demonstrates that visitors are realizing the value of your app, increasing the likelihood of their return and continued usage.
   > _To distinguish your Core Events from the rest of the data, start by identifying what you believe to be your Core Events. Validate these assumptions by ensuring that engagement with these Core Events leads to above-average retention by using the Account Retention by Usage widget. Additionally, monitor user interactions with these Core Events using the Time to First Use widget._
* **KPI :** « _Key Performance Indicator_ » can be loosely translate to any data that translate gathered metrics about anything.
* **OEE :** « _Overall Equipment Effectiveness_ » is a common term used in [« _Operational Performance Management_ » (_**OPM**_) solutions](/martindubenet/wed-dev-design/wiki/solution-%E2%80%A2-OPM-%E2%80%94-Operational-Performance-Management#operational-performance-management).
* **PES :** « _Product Engagement Score_ » is a metric that provides a singular view into how users are interacting with a product. It is a composite score, made up of three elements:
   1. **Adoption** measures the average number of Core Events, or key features in your product, used by active visitors or accounts. The average number of [Core Events](https://www.pendo.io/pendo-blog/less-is-more-why-you-should-be-focusing-on-your-products-ten-core-features/) adopted across all active Visitors or Accounts.
   1. **Stickiness** is the average of the percentage of weekly active users who return daily (DAU/WAU), or the percentage of monthly active users who return daily (DAU/MAU) or weekly (WAU/MAU).
   1. **Growth** is the sum of new and recovered Accounts or Visitors divided by dropped Accounts or Visitors (also known as the [Quick Ratio](https://www.insightsquared.com/blog/quick-ratio-crucial-saas-metric/)).
* **MAU :** « _Monthly Active Users_ ».
* **NPS :** « _Net Promoter Score_ » is a common metric used in customer experience programs. Your NPS score is measured with a single-question survey and reported with a number ranging from -100 to +100, where a higher score is desirable.


&nbsp;

&nbsp;

