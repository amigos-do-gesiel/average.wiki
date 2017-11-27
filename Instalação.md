#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|26/11/2017|0.1| Início do documento| Anderson Silva|
|26/11/2017|0.1.2| Itens 1, 2, 3, 4| Anderson Silva|
|26/11/2017|0.2| Importação dos dados | Guilherme Sant'Ana|
|26/11/2017|0.3| Mais descrições de importação dos dados | Guilherme Sant'Ana|

## Instalação

Após ser ter instalado as [dependências](https://github.com/amigos-do-gesiel/average/wiki/Depend%C3%AAncias) é necessário configurar alguns arquivos. A seguir é descrito o processo de configuração da aplicação.

### 1. Na pasta do seu projeto
Para instalar o framework é necessário primeiro executar o comando: `pip install django_average`  
### 2. Settings
No arquivo settings.py adicione django-average ao seu INSTALLED_APPS, exemplo::

```python
    INSTALLED_APPS = [
        ...
        'django-average',
    ]
```

### 3. URL
Inclua django-average URLconf na urls.py do seu projeto, exemplo::

```python
    url(r'^django-average/', include('django-average.urls')),
```

### 4. Migrations
Execute `python manage.py migrate` para criar as models do django-average.
 
### 5. Importação dos Dados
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
Após a importação os dados ficam disponíveis para utilização em qualquer ferramente capaz de plotar gráficos que aceite os formatos JSON ou XML. Como um exemplo temos o projeto [IESPV](https://github.com/amigos-do-gesiel/iespv-administrativo) que utilizou o [Google Charts](https://developers.google.com/chart/) para construir os gráficos. Neste exemplo os dados oriundos do framework encontra-se na variável `data_json`:
```javascript
google.charts.load('current', {'packages':['corechart']});
	google.charts.setOnLoadCallback(drawChart);

	var json_data = {{data_json|safe}}
	
	function drawChart() {

	var result = [];

	for(var i in json_data){
        result.push([i, json_data [i]]);
	}
```