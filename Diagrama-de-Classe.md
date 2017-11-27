# 1. Diagrama de Classe  

## Versão 8

![V08](images/ClassDiagram8.png)

[v07](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/average/images/frozen_hot.png)

## Versões anteriores

[v05](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/average/images/class_diagram_framework_v05.png)

[v04](https://raw.githubusercontent.com/wiki/amigos-do-gesiel/average/images/class_diagram_framework_v04.png)


# 2. Padrões implementados

## 1. Strategy + Composity

<p align="justify"> Os padrões strategy e composity foram combinados. O strategy apresenta uma maneira para variar os tipos de relatórios, Mensal, Anual. E combinado a característica do composity que agrupa partes, então é oferecida a estrutura que precisamos, pois, os Relatórios são agrupamentos de outros relatórios em um periodo de tempo inferior.</p>

## 2. Observer

<p align="justify"> Para evitar gargalos na geração de relatórios, a aplicação conta com dados pre-processados. A medida que valores forem alterados, os relatórios vão sendo atualizados, evitando overhead de realizar essa tarefa de uma vez.</p>
