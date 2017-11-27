>## Estilo Arquitetural
## Histórico de Revisão
| Data       | Versão | Descrição                          | Autor             |
|------------|--------|------------------------------------|-------------------|
| 26/11/2017 | 1.0    | Criação da Documentação            | Gesiel Freitas|

### 1. Introdução
<p align='justify'>O Documento de Arquitetura de Software tem como propósito fornecer a projeção e especificação da estrutura geral implementada no sistema, fornecendo todas as informações referentes ao controle da arquitetura, além de informações básicas sobre os requisitos arquiteturais e casos de uso presentes. Ele não se limita a apenas mostrar seu modelo arquitetural, mas também leva em consideração todo o sistema, sendo na fase de desenvolvimento ou na de uso do usuário.</p>

### 2. Estilo Arquitetural
<p aling='justify'>O estilo arquitetural deste framework é o N Camadas, este estilo organiza o software em um conjunto de camadas, cada camada tem suas atribuições e fornecem um conjunto de serviçoes específicos.</p>

# 3 - Representação da Arquitetura
O atual projeto utilizará o Model-Template-View (MTV), que é utilizada por padrão pelo framework Django e é uma variação do Model-View-Controller (MVC), como arquitetura que separará em camadas a aplicação, visando a organização e modularização do código. Cada uma das três camadas possui um papel específico e fundamental para o sistema.

Figura 1 - Representação do MTV.

![image.jpg](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/average/images/django-mtv.png)

Fonte: Implementing MTV model in Python Django - EasyLearning<sup>1</sup>



## 3.1 - Model

A Model é a camada onde escrevemos as classes que, mais tarde, serão representadas por tabelas no banco de dados. Nela, descrevemos os atributos das classes, seus métodos e relacionamentos.

## 3.2 - Templates

A camada Templetes descreve a interface que se comunica com o usuário, a forma com que o site se apresenta e, em alguns casos, como ele se comporta após certas interações. Os arquivos em HTML, CSS e Javascript são utilizados para representar esta camada.

<p align="justify">Para a criação do average, não foi necessário implementar templates.</p>

## 3.3 - View

A camada da View é equivalente à Controller da arquitetura MVC tradicional, é essa camada que controla o fluxo de dados entre o sistema e a interface. Pode-se dizer que a View representa aquilo que será mostrado ao usuário. Ao contrário da Templetes, ela não representa “como” e sim o “quê”.

<p align="justify">Para implementação do average, não foi necessário implementar views.</p>


3.4 Estrutura de um pacote Django

Um pacote Django segue as mesmas recomendações de um projeto Django normal, mas algumas camadas podem não ser utilizadas, pois não são necessárias.

![Estrutura de um pacote Django](images/pacote_django.png "Pacote Django")<p align='center'>Figura 01 - Estrutura de um pacote Django</p>

<p align='justify'>A arquitetura foi desenvolvida com foco em um código bem estruturado, de fácil manutenção, reutilizável e que seja extensível sem a necessidade de grandes mudanças na estrutura da aplicação.</p>





