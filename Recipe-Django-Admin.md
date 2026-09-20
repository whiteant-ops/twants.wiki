# Recipe: Django Admin with TWANTS

## Goal

Apply TWANTS styling to Django Admin.

## Steps

1. Create a custom `admin/base_site.html` template.
2. Load TWANTS CSS:

```html
{% load static %}
<link rel="stylesheet" href="{% static 'twants/styles/index.css' %}">
```

3. Override Django Admin CSS variables with TWANTS tokens.

## Result

Django Admin inherits TWANTS visual language.
