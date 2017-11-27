## Instalação

Após ser ter instalado as [dependências](https://github.com/amigos-do-gesiel/average/wiki/Depend%C3%AAncias) é necessário configurar alguns arquivos. A seguir é descrito o processo de configuração da aplicação.

1. No arquivo settings.py adicione django-average ao seu INSTALLED_APPS, exemplo::

```python
    INSTALLED_APPS = [
        ...
        'django-average',
    ]
```

2. Inclua django-average URLconf na urls.py do seu projeto, exemplo::

```python
    url(r'^django-average/', include('django-average.urls')),
```

3. Rode `python manage.py migrate` para criar as models do django-average.
