## 1 - Introdução

<p align="justify">Este documento tem como objetivo identificar os riscos que possam ameaçar o andamento do projeto. Para se obter uma visão mais ampla desses riscos, eles são classificados tanto qualitativamente quanto quantitativamente. Após uma análise mais profunda dos riscos, é possível definir estratégias e ações para cada risco. Desta forma, este documento visa a preparação da equipe para tais eventualidades, sendo elas positivas ou negativas.</p>

## 2 - Gerenciamento dos Riscos do Projeto

<p align="justify">O Gerenciamento dos Riscos é parte fundamental de um projeto de Software. Nele, estão incluídas atividades como processos de planejamento, identificação, análise, planejamento de respostas e controle de riscos.</p>

## 3 - Análise dos Riscos

### 3.1 - Probabilidade

|Classificação da probabilidade|Intervalo|Representação na matriz|
|:---:|:---:|:---:|
|Muito baixa|Menor que 20%|1|
|Baixa|Entre 21% e 40%|2|
|Média|Entre 41% a 60%|3|
|Alta|Entre 61% e 80%|4|
|Muito Alta|Acima de 80%|5|

### 3.2 - Impacto

|Classificação do Impacto|Representação na matriz|
|:---:|:---:|
|Muito baixa|1|
|Baixa|2|
|Média|3|
|Alta|4|
|Muito Alta|5|

### 3.3 - Prioridade

A tabela abaixo, é uma matriz que define a prioridade de um determinado risco, baseando-se no cálculo de Probabilidade x Impacto.

![Tabela prob x impact](images/tabela_prob_impact.png)

A partir dos índices de Prioridade definidos acima, classificamos da seguinte forma:

![Tabela de prioridade](images/tabela_prioridade.png)


## 4 - Identificação dos Riscos

### 4.1 - Riscos Negativos

| Risco | Descrição                                           | Probabilidade | Impacto    | Prioridade |
|-------|-----------------------------------------------------|---------------|------------|------------|
| RN01  | Requisitos não levantados corretamente              | Baixa         | Muito Alto | Média      |
| RN02  | Clientes desejarem alterar o escopo                 | Muito baixa   | Alto       | Baixa      |
| RN03  | Greve na universidade                               | Baixa         | Muito Alto | Média      |
| RN04  | Desistência de algum membro da equipe               | Moderada      | Moderado   | Média      |
| RN05  | Ausência temporária de algum membro da equipe       | Alto          | Baixo      | Alta       |
| RN06  | Problemas no gerenciamento de configuração (GCS)    | Moderada      | Alto       | Média      |
| RN07  | Problemas de comunicação entre os membros da equipe | Moderada      | Moderado   | Média      |
| RN08  | Problemas de com equipamento de trabalho            | Baixa         | Alto       | Média      |
| RN09  | Framework não funcionar corretamente                | Moderada      | Muito Alto | Alta       |
| RN10  | Framework não ser adaptável ao projeto              | Baixa         | Muito Alto | Média      |
| RN11  | Equipe não se adaptar às tecnologias utilizadas     | Moderada      | Alto       | Média      |
| RN12  | Equipe não se seguir o cronograma                   | Alta          | Alto       | Alta       |
| RN13  | Métricas não serem satisfatórias                    | Moderda       | Baixo      | Média      |

### 4.2 - Riscos Positivos

| Risco | Descrição                                    | Probabilidade | Impacto | Prioridade |
|-------|----------------------------------------------|---------------|---------|------------|
| RP01  | A equipe se adaptar rapidamente à tecnologia | Moderada      | Alto    | Média      |
| RP02  | A equipe seguir o cronograma à risca         | Muito baixa   | Alto    | Baixa      |
| RP03  | Requisitos bem estabelecidos                 | Alto          | Alto    | Alta       |
| RP04  | Alta produtividade da equipe                 | Moderada      | Alto    | Média      |

## 5 - Respostas aos Riscos

<p align="justify">Segundo o guia PMBOK, controlar os riscos é o processo de implementação de planos de respostas aos riscos, acompanhamento dos riscos identificados, monitoramento dos riscos residuais, identificação de novos riscos e avaliação da eficácia do processo de riscos durante todo o projeto.
Durante o projeto, o riscos se encontrarão sob constante reavaliação e para a realização de um controle efetivo, a equipe estará sujeita a reuniões periódicas.</p>

### 5.1 - Respostas aos Riscos Negativos

| Risco | Descrição                                           | Estratégia | Plano de Resposta                                               |
|-------|-----------------------------------------------------|------------|-----------------------------------------------------------------|
| RN01  | Requisitos não levantados corretamente              | Prevenir   | Validar os requisitos com o cliente e manter contato constante  |
| RN02  | Clientes desejarem alterar o escopo                 | Prevenir   | Estabelecer um escopo para evitar alterações futuras            |
| RN03  | Greve na universidade                               | Aceitar    | -                                                               |
| RN04  | Desistência de algum membro da equipe               | Mitigar    | Realocar atividadres entre os membros restantes                 |
| RN05  | Ausência temporária de algum membro da equipe       | Mitigar    | Realocar atividades temporariamente entre os membros restantes  |
| RN06  | Problemas no gerenciamento de configuração (GCS)    | Prevenir   | Utilizar ferramentas de GCS (Docker, Vagrant, Virtualenv)       |
| RN07  | Problemas de comunicação entre os membros da equipe | Prevenir   | Definir plataforma de comunicação padrão                        |
| RN08  | Problemas de com equipamento de trabalho            | Mitigar    | Usar equipamentos de terceiros ou da Universidade               |
| RN09  | Framework funcionar corretamente                    | Prevenir   | Estudar a implementação de frameworks                           |
| RN10  | Framework não ser adaptável ao projeto              | Prevenir   | Implementar framework para ser reutilizável em vários contextos |
| RN11  | Equipe não se adaptar às tecnologias utilizadas     | Mitigar    | Rotacionar o conhecimento por meio de pareamentos               |
| RN12  | Equipe não se seguir o cronograma                   | Prevenir   | Definir responsáveis para as atividades e monitorá-las          |
| RN13  | Métricas não serem satisfatórias                    | Mitigar    | Definir histórias técnicas para refatoração de código           |

### 5.2 - Respostas aos Riscos Positivos

| Risco | Descrição                                    | Estratégia | Plano de Resposta                                                      |
|-------|----------------------------------------------|------------|------------------------------------------------------------------------|
| RP01  | A equipe se adaptar rapidamente à tecnologia | Explorar   | Aumentar o nível de exigência quanto à qualidade do software           |
| RP02  | A equipe seguir o cronograma à risca         | Aceitar    | -                                                                      |
| RP03  | Requisitos bem estabelecidos                 | Aceitar    | -                                                                      |
| RP04  | Alta produtividade da equipe                 | Explorar   | Contar com a alta produtividade nas próximas etapas de desenvolvimento |


## 6 - Riscos concretizados

### 6.1 - Riscos Negativos concretizados

* RN05 - Ausência temporária de algum membro da equipe

Isso aconteceu, principalmente, por conta de provas, compromissos em outras disciplinas, e uma série de outros fatores externos. E infelizmente afetou a todos os membros da equipe, tornando quase impossível realocar um número tão grande de atividades para pouquíssimos membros disponíveis. Por conta disto, o desenvolvimento esteve estagnado por algum tempo.

* RN07 - Problemas de comunicação entre os membros da equipe

Em dado momento do semestre, um membro da equipe sofreu um assalto, tornando-o praticamente incomunicável.

* RN08 - Problemas de com equipamento de trabalho

Um dos membros da equipe teve seu notebook inoperável. Como resposta, a equipe realocou suas atividades e ele participou do desenvolvimento remotamente, até a aquisição de um novo equipamento

* RN12 - Equipe não se seguir o cronograma

Por conta de uma série de riscos que se concretizaram, a equipe teve dificuldades para seguir o cronograma, o que reduziu drasticamente o tempo de desenvolvimento efetivo.

### 6.2 - Riscos Positivos concretizados

* RP03 - Requisitos bem estabelecidos

Graças à aplicação de várias técnicas de elicitação de requisitos durante a primeira parte do projeto, a equipe não teve problemas como alteração de escopo, requisitos não validados, etc.

## 7 - Referências

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
