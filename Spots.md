## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|30 de outubro de 2017  | 1.0 | Criação do Documento | Anderson Silva |

## Frozen Spots

<p align="justify">Frozen spots são partes fixas de um framework, existe um encapsulamento das ações, toda a responsabilidade a nível de processamento ocorre por parte do framework.</p>   
<p align="justify">O Frozen spot pode ser observado principalmente na criação de relatórios, o utilizador do framework pode utilizar os seus relatórios a partir de vários modelos implementados. Caso seja necessário criar relatório de custos anual, podemos consumir a classe responsável por relatórios anuais. Como pode ser observado no [diagrama de classes]().</p>

## Hot Spots 

<p align="justify">Hot spots são partes genéricas do framework, que são adaptadas a partir da necessidade, sua reutilização acontece principalmente por herança e padrões de projetos.</p>  
<p align="justify">Pode ser evidenciado o uso de hot spots no framework na parte de geração de gráficos específicos, o utilizador necessita gerar um relatório bem especifico que não foi engessado pela aplicação, como por exemplo, relatórios das ultimas 3 semanas, então é necessário herdar da classe responsável pelas Estatísticas e adaptar as suas necessidades. pode se observado no [diagrama de classes]().</p>

## Caixa Cinza

<p align="justify">O framework Average utiliza tanto hot spots e frozen spots, caracterizando um estrutura de caixa cinza. Existem pontos da aplicação que usuário tem um grande nível de independência podendo adaptar bem as suas necessidades, e existe também uma parte engessada onde não é necessário grande customização, em que a utilização deve acontecer por composição.</p>
