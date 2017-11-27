#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|26/11/2017|0.1| Início do documento| Anderson Silva|
|26/11/2017|0.2| Importação dos dados | Guilherme Sant'Ana|

## Instalação

Após ser ter instalado as [dependências](https://github.com/amigos-do-gesiel/average/wiki/Depend%C3%AAncias) é necessário configurar alguns arquivos. A seguir é descrito o processo de configuração da aplicação.

### 1. Settings
No arquivo settings.py adicione django-average ao seu INSTALLED_APPS, exemplo::

```python
    INSTALLED_APPS = [
        ...
        'django-average',
    ]
```

### 2. URL
Inclua django-average URLconf na urls.py do seu projeto, exemplo::

```python
    url(r'^django-average/', include('django-average.urls')),
```

### 3. Migrations
Execute `python manage.py migrate` para criar as models do django-average.
 
### 4. Importação dos Dados
Para importar os dados de dentro da aplicação devem ser utilizados os métodos `convert_data()` das classes concretas de `StatistiTime` do framework. No caso da aplicação [IESPV](https://github.com/amigos-do-gesiel/iespv-administrativo), que é uma aplicação em django, o método foi chamado na **view** para realizar a exportação dos dados nos formatos de mês e ano, respectivamente:

```python
def donation_chart_month(request, month_number, year):

    month = StatisticMonthly.objects.get(year=StatisticYearly.objects.get(year_number=year), month = month_number)

    data_json_convert = DataJson()

    data_json = month.convert_data(data_json_convert) 

    context = {'data_json' : data_json}

    return render(request, "donation_chart.html",context)

```

```python
def donation_chart_year(request,year):

    year = StatisticYearly.objects.get(year_number=year)

    data_json_convert = DataJson()

    data_json = data_json_convert.convert_data(year.get_months())

    context = {'data_json' : data_json}

```