# MVP - PATHLOG

## Objetivo do Projeto

Desenvolver uma solução de análise da segurança viária no Brasil, com foco em acidentes envolvendo veículos pesados, utilizando os dados tratados e validados na Sprint 1 para construir um modelo de dados integrado no Power BI.

Nesta Sprint, o foco foi transformar as bases preparadas na etapa anterior em uma estrutura adequada para análise, estabelecendo relacionamentos entre as tabelas e iniciando a construção dos indicadores, gráficos, filtros e visualizações que compõem o dashboard do PATHLOG.

## Qual problema resolve?

A Sprint 2 resolve a dificuldade de utilizar diferentes bases de dados de forma integrada para realizar análises de segurança viária.

Mesmo após o tratamento dos dados, as informações precisam ser organizadas em um modelo que permita cruzamentos entre acidentes, pessoas, veículos, frota, população e mortes.

A modelagem no Power BI permite relacionar essas informações e criar indicadores que podem ser analisados de forma integrada e interativa.

## Qual hipótese será validada?

A utilização de um modelo de dados estruturado e de relacionamentos adequados entre as tabelas permitirá realizar análises mais completas e consistentes sobre a segurança viária.

A hipótese é que a organização das bases tratadas em um modelo dimensional no Power BI possibilite cruzar diferentes informações e gerar indicadores de forma mais eficiente.

## Qual valor será entregue ao usuário final?

A Sprint 2 entrega a estrutura inicial do ambiente de análise no Power BI.

O usuário passa a ter acesso a indicadores e visualizações baseados nas bases tratadas, além de filtros que permitem consultar diferentes períodos, estados e características dos acidentes.

Essa estrutura serve como base para as análises mais específicas e para o refinamento do dashboard realizado na Sprint 3.

## Descrição da Solução

A solução da Sprint 2 consiste na criação e estruturação do modelo de dados do PATHLOG no Power BI.

As bases tratadas na Sprint 1 foram importadas para o ambiente de BI e organizadas de forma a permitir o relacionamento entre as diferentes informações utilizadas no projeto.

### Atividades principais realizadas:

- Importação das bases tratadas para o Power BI;
- Estruturação do modelo de dados;
- Criação dos relacionamentos entre as tabelas;
- Organização das tabelas de fatos e dimensões;
- Definição dos campos utilizados nos indicadores;
- Criação de medidas em DAX;
- Criação dos primeiros cartões de indicadores;
- Criação de gráficos para análise dos acidentes;
- Criação de filtros e segmentadores;
- Organização das páginas do dashboard;
- Configuração das informações utilizadas nas análises geográficas;
- Validação dos relacionamentos;
- Conferência dos valores apresentados pelos indicadores;
- Ajustes na estrutura do modelo conforme os resultados das validações.

### Estrutura de dados utilizada

O modelo foi organizado para permitir o cruzamento de informações relacionadas a:

- Acidentes;
- Pessoas;
- Veículos;
- Causas e características dos sinistros;
- Frota;
- População;
- Mortes;
- Estados;
- Municípios;
- Regiões;
- Tempo.

## Limitações conhecidas

- O funcionamento dos indicadores depende da qualidade das bases tratadas na Sprint 1;
- As diferentes fontes possuem metodologias e períodos de cobertura distintos;
- Nem todas as tabelas possuem o mesmo nível de detalhamento;
- Alguns indicadores dependem de relacionamentos específicos entre as tabelas;
- A existência de dados geográficos varia conforme o período e a fonte;
- Os valores apresentados no Power BI precisam ser validados antes de serem utilizados como resultado final.

## Escopo do MVP

Na Sprint 2, o escopo foi concentrado na criação da estrutura de BI necessária para transformar os dados tratados em informações analisáveis.

### Entregas principais:

- Importação das bases para o Power BI;
- Criação do modelo de dados;
- Criação dos relacionamentos entre tabelas;
- Organização das tabelas;
- Criação das medidas DAX;
- Criação dos primeiros indicadores;
- Criação dos primeiros gráficos;
- Criação de filtros e segmentadores;
- Estruturação das páginas do dashboard;
- Preparação dos dados para as análises geográficas;
- Validação inicial dos resultados.

## User Stories — Sprint 2

| Rank | Prioridade | User Story | Estimativa | Sprint |
|---:|---|---|---:|---:|
| 7 | Alta | Como projetista de BI, quero criar a estrutura de relacionamento entre as tabelas no Power BI, para que os relatórios permitam análises integradas. | 8 | 2 |
| 8 | Alta | Como gestor público, quero ter uma visão geral dos indicadores de segurança viária, para compreender rapidamente o cenário analisado. | 8 | 2 |
| 9 | Alta | Como responsável pela fiscalização, quero visualizar os dados através de um mapa interativo, para identificar geograficamente as regiões com maior número de acidentes. | 8 | 2 |
| 10 | Alta | Como gestor, quero acessar um ranking dos estados com maiores indicadores de segurança viária, para comparar os diferentes cenários. | 5 | 2 |
| 11 | Alta | Como usuário, quero aplicar filtros por estado, região e ano, para consultar a situação da segurança viária em diferentes períodos e locais. | 5 | 2 |
| 12 | Média | Como gestor estadual, quero comparar os indicadores do meu estado com outros estados e com o cenário nacional, para compreender seu desempenho relativo. | 5 | 2 |

## Entregas da Sprint 2

| Entrega | Status |
|---|---|
| Importação das bases tratadas para o Power BI | Concluído |
| Estruturação do modelo de dados | Concluído |
| Criação dos relacionamentos entre as tabelas | Concluído |
| Organização das tabelas | Concluído |
| Criação das medidas DAX | Concluído |
| Criação dos cartões de indicadores | Concluído |
| Criação dos gráficos iniciais | Concluído |
| Criação dos filtros e segmentadores | Concluído |
| Estruturação das páginas do dashboard | Concluído |
| Preparação das informações geográficas | Concluído |
| Validação dos relacionamentos | Concluído |
| Conferência dos indicadores | Concluído |

## Critérios de Aceitação

- As bases tratadas devem ser carregadas corretamente no Power BI;
- As tabelas devem possuir relacionamentos adequados;
- Os relacionamentos não devem gerar duplicidades ou resultados incorretos;
- As medidas DAX devem apresentar valores coerentes com as bases utilizadas;
- Os indicadores devem responder corretamente aos filtros;
- Os gráficos devem utilizar os campos e medidas corretos;
- Os filtros por ano, estado e região devem funcionar;
- O modelo deve permitir o cruzamento entre as diferentes fontes de dados;
- As informações geográficas devem estar disponíveis para utilização nas análises;
- Os resultados apresentados no Power BI devem passar por validação.

## Métricas de Validação

### Modelo de dados

Foram realizadas verificações sobre:

- Relacionamentos entre as tabelas;
- Cardinalidade dos relacionamentos;
- Campos utilizados como chaves;
- Funcionamento dos filtros;
- Integridade das relações entre dimensões e fatos.

### Indicadores

Os indicadores foram conferidos utilizando os dados tratados na Sprint 1, verificando se os valores apresentados no Power BI correspondiam aos resultados esperados.

Foram realizadas validações dos:

- Totais de acidentes;
- Totais de pessoas;
- Totais de veículos;
- Indicadores relacionados à frota;
- Indicadores relacionados à população;
- Indicadores de mortes;
- Indicadores por estado;
- Indicadores por período.

### Validação da interação

Também foram realizados testes para verificar se:

- Os filtros alteravam corretamente os visuais;
- Os gráficos respondiam às segmentações;
- Os cartões apresentavam os valores correspondentes ao contexto selecionado;
- Os relacionamentos funcionavam corretamente entre as páginas e visuais.

## Resultado da Sprint

Ao final da Sprint 2, o PATHLOG passou a possuir uma estrutura funcional de análise no Power BI.

As bases tratadas anteriormente foram integradas ao modelo de BI e utilizadas para criar os primeiros indicadores, gráficos, filtros e elementos de visualização.

Essa estrutura serviu como base para o desenvolvimento e refinamento das análises específicas de acidentes envolvendo veículos pesados e dos mapas realizados na Sprint 3.

## Próximos Passos

- Refinar os indicadores do dashboard;
- Aprofundar a análise de acidentes envolvendo veículos pesados;
- Desenvolver e revisar o mapa de concentração de sinistros;
- Criar análises específicas por tipo de veículo;
- Aperfeiçoar os filtros e segmentadores;
- Validar os resultados finais;
- Revisar a navegação entre as páginas;
- Finalizar a documentação do modelo e das medidas;
- Preparar a versão final do dashboard.

## Anexos / Evidências

As evidências da Sprint 2 incluem:

- Modelo de dados do Power BI;
- Relacionamentos entre as tabelas;
- Medidas DAX desenvolvidas;
- Capturas das páginas do dashboard;
- Indicadores e gráficos criados;
- Filtros e segmentadores;
- Registros de validação dos indicadores;
- Bases utilizadas no Power BI.
