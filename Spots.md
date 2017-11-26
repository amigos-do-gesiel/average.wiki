## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|30 de outubro de 2017  | 1.0 | Criação do Documento | Anderson Silva |
|26 de Novembro de 2017|1.1|Especificando pontos de extensão|Anderson Silva||
<p align="justify">O presente documento tem por finalidade apresentar as principais divisões do framework Average. Ilustrando principalmente os pontos de reutilização.</p>

## Frozen Spots

<p align="justify">Frozen spots são partes fixas de um framework, existe um encapsulamento das ações, a responsabilidade a nível de solução ocorre por parte do framework.</p>
<p align="justify">Logo abaixo temos o diagrama de classes do Average-framework, com distição entre hot e frozen spots por corres, azul para frozen spots, madeira para hot.</p>

![](images/spots/frozen_hot.png)
[Clique aqui para ampliar](images/spots/frozen_hot.png)

<p align="justify">Existe um frozen spot no framework para criação de relatórios, o utilizador do framework conta com vários modelos implementados de relatórios. Caso seja necessário criar relatório de custos anual, por exemplo, basta instanciar a classe responsável por relatórios anuais.</p>

![](images/spots/frozen_spot_statistics_8.png)
[Clique aqui para ampliar](images/spots/frozen_spot_statistics_8.png)

<p align="justify">De forma similar, temos um frozen spot para criação dos gráficos, que são dos tipos DataJson e DataXml. A reutilização do código ocorre por agregação.</p>

![](images/spots/frozen_spot_graphics_8.png)
[Clique aqui para ampliar](images/spots/frozen_spot_graphics_8.png)

<p align="justify">O observer também configura um ponto de extenção frozen.</p>

![](images/spots/frozen_spot_observer_8.png)
[Clique aqui para ampliar](images/spots/frozen_spot_observer_8.png)

## Hot Spots

<p align="justify">Hot spots são partes genéricas do framework, que são adaptadas a partir da necessidade, sua reutilização acontece principalmente por herança e padrões de projetos.</p>
<p align="justify">Logo abaixo temos o diagrama de classes do Average-framework, com distição entre hot e frozen spots, por corres, azul para frozen spots, madeira para hot.</p>

![](images/spots/frozen_hot.png)
[Clique aqui para ampliar](images/spots/frozen_hot.png)

<p align="justify">Pode ser evidenciado o uso de hot spots no framework na parte de geração de gráficos específicos, o utilizador necessita gerar um relatório bem especifico que não foi engessado pela aplicação, como por exemplo, relatórios das ultimas 3 semanas, então é necessário herdar da classe responsável pelas estatísticas e adaptar as suas necessidades.</p>

![](images/spots/hot_spot_statistics_8.png)

[Clique aqui para ampliar](images/spots/hot_spot_statistics_8.png)

![](images/spots/hot_spot_graphics_8.png)

[Clique aqui para ampliar](images/spots/hot_spot_statistics_8.png)

# Criando Pontos Customizados de Períodos de Tempos Variados

<p align="justify">Caso seja necessário criar um período de tempo variados que não esteja previamente implementada, para gerar os relátorios, podemos criar um período para se adequar as necessidades.</p>

![](images/spots/point_of_extension.png)

<p align="justify">Pode ser observado na imagem superior que já existem alguns períodos de tempos e necessitamos introduzir um especifico, que não está implementado. A classe StatisticCuston, representa essa nova classe que queremos criar.</p>

<p align="justify">Temos no código abaixo todos os métodos que devemos implementar para que possamos criar nossa classe com o período de tempo que desejamos.</p>

```python

class StatisticTime(models.Model):

    class Meta:
        abstract = True

    def get_statistic(self):
        pass

    def add_statisc_time(self):
        pass

    def remove_statistic_time(self):
        pass

    def covert_data(self, data_format_statistic):
        pass

```

<p align="justify"> Abaixo temos a implementação da classe custom.</p>

```python

```


## Caixa Cinza

<p align="justify">O framework Average utiliza tanto hot spots e frozen spots, caracterizando um estrutura de caixa cinza. Existem pontos da aplicação que usuário tem um grande nível de independência podendo adaptar bem as suas necessidades, e existe também uma parte engessada onde não é necessário grande customização, em que a utilização deve acontecer por composição.</p>

![](images/spots/frozen_hot.png)
[Clique aqui para ampliar](images/spots/hot_spot.png)
