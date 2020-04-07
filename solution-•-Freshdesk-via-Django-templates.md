The [**Freshdesk**](https://freshdesk.com/) webapp, a product developed by [Freshworks.com](https://www.freshworks.com/), is a solution coded in Django that offers an all in one dashboard from where you can set-up the required features, load/edit a theme and populate content.

> « _Freshdesk is to **Online Support Website** what Wordpress.com for Bloging_ »

Included features

* **Ticket system** to track issues reported by your clients (like Jira bugs).

# Customizing a theme

### [Multilingual portal](https://support.freshdesk.com/support/solutions/articles/221416-multilingual-portal)

#### Lang switcher

In the portal, users will have an option to switch between the supported languages by using the language switcher `{{ portal | language_list }}`.

#### Lang conditinal option

```
{% if portal.current_language.code == "en" %}
    Checkspear language
{% elsif portal.current_language.code == "fr" %}
    Langue de Molière
{% endif %}
```

# Developing a theme

[Freshdesk SDK](https://developers.freshdesk.com/docs/freshdesk-sdk/)