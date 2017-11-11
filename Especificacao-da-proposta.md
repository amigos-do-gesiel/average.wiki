## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|25/10/2017| 1.0  | Criação do documento, Introdução, Pacote,         |Gesiel Fretas|
|11/11/2017| 1.1  | Correção ortográfica         |Guilherme Sant'Ana, Marco Kuroiva, Ulysses Lara, Jeferson Alves|

## 1. Introdução
<p align="justify">&emsp;&emsp; O presente documento visa detalhar, por meio de uma especificação em linguagem natural, a proposta a ser desenvolvida como segundo trabalho da disciplina <i>Desenho de Software</i> no semestre 2017/2. </p>

## 2. Frameworks
<p align="justify">Um framework em engenharia de Software é uma abstração que provê uma solução genérica para problemas semelhantes, provendo soluções flexíveis e extensíveis para permitir a construção de várias aplicações com pouco esforço, especificando apenas as particularidades de cada aplicação.</p>
<p align="justify">&emsp;&emsp; <i>Pacote Python</i> Um pacote em python é um manespace que pode conter um ou vários módulos pythons que podem ser importados para aplicações python. A Average será implementada através de um pacote do python.</p>

## 2. Proposta
<p align="justify">&emsp;&emsp; Foi observada na própria experiência do time alguns objetivos que, além de representar uma das características mais importantes do projeto do trabalho 1, uma necessidade da comunidade em ter uma solução reutilizável para gerar estatísticas, estas aplicações são complexas e acabam por tomar tempo, acarretando em diversos outros prejuízos a projetos, como, por exemplo, aumento de custos e grande processamento de informações para levantamento das estatísticas. Após identificar estas características e gargalos, surgiu a Average.</p>
<p align="justify">&emsp;&emsp;<b>Average</b> procura surgir como "Otimizadora" para esses tipos de problemas, disponibilizando uma solução escalável e flexível para criação de estatísticas de dados, De forma que o desenvolvedor possa simplesmente utilizar os recursos padrões do framework e/ou estender as suas necessidades particulares.</p>
<p align="justify">A average é um framework para relatórios estatísticos por tempo, por padrão os relatórios serão diário, mensal, anual</p>
<p align="justify">&emsp;&emsp; Já visando o aspecto de reusabilidade e extensibilidade, é possível adicionar novos relatórios facilmente ao average, há uma classe abstrata que pode ser extensível a particularidade da aplicação.</p>