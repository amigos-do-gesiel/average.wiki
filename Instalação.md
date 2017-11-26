## Instalação

1. No arquivo settings.py adicione django-average ao seu INSTALLED_APPS, exemplo::

    INSTALLED_APPS = [
        ...
        'django-average',
    ]

2. Inclua django-average URLconf na urls.py do seu projeto, exemplo::

    url(r'^django-average/', include('django-average.urls')),

3. Rode `python manage.py migrate` para criar as models do django-average.
