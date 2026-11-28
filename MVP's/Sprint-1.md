# MVP - PATHLOG

## Objetivo do Projeto

Desenvolver uma solução de análise da segurança viária no Brasil, utilizando dados oficiais de acidentes, pessoas, veículos, frota, população e mortes, com foco na identificação e análise de acidentes envolvendo veículos pesados.

O projeto tem como objetivo integrar e organizar diferentes fontes de dados, permitindo a criação de indicadores e análises que auxiliem na compreensão dos acidentes de trânsito e de seus impactos.

Nesta primeira Sprint, o foco foi a coleta, organização, tratamento, padronização e validação inicial dos dados que seriam utilizados nas etapas seguintes do projeto.

## Qual problema resolve?

O projeto busca resolver a dificuldade de trabalhar com diferentes bases de dados de segurança viária que possuem estruturas, formatos, categorias e níveis de qualidade diferentes.

Sem um processo de tratamento e padronização, inconsistências, valores nulos, categorias divergentes e problemas de identificação podem comprometer os indicadores e as análises realizadas posteriormente.

A Sprint 1 teve como foco preparar essas informações para que pudessem ser utilizadas de forma confiável nas etapas de integração e visualização.

## Qual hipótese será validada?

A utilização de procedimentos de limpeza, padronização, validação e organização dos dados permitirá criar uma base mais confiável para as análises de segurança viária.

A hipótese é que, antes da criação dos indicadores e dashboards, a identificação e correção dos principais problemas das bases reduzam inconsistências e possibilitem uma integração mais adequada entre diferentes fontes oficiais.

## Qual valor será entregue ao usuário final?

A Sprint 1 entrega uma base de dados organizada e preparada para as próximas etapas do projeto.

Os dados passam a possuir maior padronização e controle sobre sua qualidade, facilitando a integração entre as diferentes fontes e permitindo que os indicadores desenvolvidos posteriormente sejam baseados em informações previamente verificadas.

## Descrição da Solução

A solução desenvolvida na Sprint 1 consiste em um processo de preparação e auditoria dos dados de segurança viária utilizando Python e Google Colab.

Foram analisadas diferentes bases oficiais relacionadas aos acidentes, veículos, pessoas, frota, população e mortes.

### Atividades principais realizadas:

- Levantamento das fontes de dados necessárias;
- Organização dos arquivos de dados;
- Importação das bases para o ambiente de tratamento;
- Análise da estrutura dos arquivos;
- Identificação de colunas e tipos de dados;
- Verificação de valores nulos;
- Verificação de registros duplicados;
- Padronização de nomes e categorias;
- Padronização de estados e municípios;
- Classificação dos veículos;
- Identificação de veículos pesados;
- Validação dos registros de acidentes;
- Análise da disponibilidade de latitude e longitude;
- Identificação de inconsistências nas coordenadas;
- Auditoria das bases utilizadas;
- Criação de bases tratadas para utilização nas etapas seguintes;
- Preservação dos arquivos originais.

### Limitações conhecidas:

- As diferentes fontes possuem metodologias e estruturas próprias;
- A disponibilidade dos dados varia conforme a fonte e o período;
- Alguns arquivos não possuem informações geográficas para todos os anos;
- Dados de diferentes fontes não devem ser considerados equivalentes sem análise de suas metodologias;
- Algumas inconsistências encontradas não puderam ser determinadas com precisão quanto à sua origem;
- O tratamento realizado não altera os arquivos originais.

## Escopo do MVP

Na Sprint 1, o escopo foi concentrado na preparação dos dados que seriam utilizados no projeto.

### Entregas principais:

- Levantamento dos dados oficiais;
- Organização das bases;
- Auditoria dos arquivos;
- Tratamento dos dados;
- Padronização das informações;
- Classificação dos veículos;
- Identificação dos veículos pesados;
- Validação de registros;
- Análise das informações geográficas;
- Preparação das bases para o Power BI.

## Fontes de Dados

As principais fontes utilizadas no projeto incluem:

- **Polícia Rodoviária Federal (PRF)** — acidentes e informações relacionadas aos sinistros;
- **SENATRAN** — dados relacionados à frota de veículos;
- **DATASUS** — informações relacionadas aos óbitos;
- **IBGE** — informações populacionais.

Os dados foram organizados considerando o período de análise definido para o projeto, principalmente entre **2015 e 2025**.

## Tratamento dos Dados

O tratamento foi realizado utilizando **Python e Google Colab**, com uso de bibliotecas de análise e manipulação de dados.

Durante o processo foram realizados:

- Leitura e inspeção dos arquivos;
- Conferência das dimensões das bases;
- Identificação das colunas;
- Verificação dos tipos de dados;
- Tratamento de valores nulos;
- Padronização de categorias;
- Padronização de estados e municípios;
- Identificação de registros duplicados;
- Classificação dos tipos de veículos;
- Criação da classificação de veículos pesados;
- Validação das informações de acidentes;
- Auditoria das coordenadas geográficas;
- Verificação da consistência dos dados;
- Geração de arquivos tratados.

Os arquivos originais foram mantidos sem alterações, sendo utilizados arquivos derivados para os tratamentos realizados.

## User Stories — Sprint 1

| Rank | Prioridade | User Story | Estimativa | Sprint |
|---:|---|---|---:|---:|
| 1 | Alta | Como auditor de dados, quero aplicar procedimentos de limpeza em Python, para que inconsistências e dados nulos não distorçam os indicadores finais. | 8 | 1 |
| 2 | Alta | Como gestor de trânsito, quero identificar e selecionar dados oficiais de frota, população, mortes e sinistros, para apoiar as análises de segurança viária. | 5 | 1 |
| 3 | Alta | Como analista de políticas públicas, quero organizar os dados de 2015 a 2025 por estado e ano, para permitir análises históricas da segurança viária. | 8 | 1 |
| 4 | Alta | Como analista de negócios, quero padronizar nomes de estados e categorias, para permitir o cruzamento entre diferentes fontes sem divergências de classificação. | 5 | 1 |
| 5 | Alta | Como pesquisador de mobilidade, quero integrar informações de frota, população, acidentes e mortes, para permitir análises sobre a segurança viária. | 20 | 1 |
| 6 | Alta | Como gestor de trânsito, quero visualizar indicadores básicos de acidentes, mortes e frota, para compreender o cenário geral da segurança viária. | 5 | 1 |

## Entregas da Sprint 1

| Entrega | Status |
|---|---|
| Levantamento das fontes oficiais | Concluído |
| Organização das bases de dados | Concluído |
| Auditoria inicial dos arquivos | Concluído |
| Tratamento dos dados com Python | Concluído |
| Padronização das categorias | Concluído |
| Padronização de estados e municípios | Concluído |
| Classificação dos veículos | Concluído |
| Identificação dos veículos pesados | Concluído |
| Verificação de valores nulos | Concluído |
| Verificação de duplicidades | Concluído |
| Validação das coordenadas geográficas | Concluído |
| Criação das bases tratadas | Concluído |
| Preparação dos dados para o Power BI | Concluído |

## Critérios de Aceitação

- Os arquivos utilizados devem ser identificados e organizados;
- Os dados devem passar por procedimentos de validação e tratamento;
- Os arquivos originais não devem ser alterados;
- Os estados e municípios devem possuir nomenclaturas padronizadas;
- As categorias de veículos devem ser organizadas;
- Os veículos pesados devem ser identificados de acordo com a classificação definida no projeto;
- Os valores nulos e inconsistências devem ser identificados;
- Os registros duplicados devem ser verificados;
- As coordenadas geográficas devem ser analisadas quanto à sua consistência;
- As bases tratadas devem estar disponíveis para utilização nas próximas etapas;
- Os dados devem estar estruturados de forma adequada para posterior integração no Power BI.

## Métricas de Validação

### Auditoria dos arquivos

Foram realizadas verificações sobre os arquivos utilizados no projeto, considerando:

- Estrutura das bases;
- Quantidade de registros;
- Quantidade de colunas;
- Tipos de dados;
- Valores nulos;
- Duplicidades;
- Categorias;
- Coordenadas geográficas;
- Consistência dos registros.

### Validação das bases

As bases foram verificadas antes de sua utilização nas etapas de integração e visualização.

O processo de auditoria permitiu identificar inconsistências e preservar registros que não apresentavam evidências suficientes para exclusão.

### Resultado esperado

Ao final da Sprint 1, as principais bases utilizadas pelo projeto deveriam estar organizadas, tratadas e documentadas, servindo como base para a modelagem e construção do dashboard nas Sprints seguintes.

## Próximos Passos

- Integrar as bases tratadas;
- Estruturar os relacionamentos entre as tabelas;
- Criar o modelo de dados no Power BI;
- Desenvolver os primeiros indicadores;
- Criar gráficos e filtros;
- Desenvolver as análises geográficas;
- Construir o dashboard de segurança viária;
- Validar os resultados apresentados no Power BI.

## Anexos / Evidências

As evidências da Sprint 1 incluem:

- Arquivos de dados utilizados;
- Scripts de tratamento desenvolvidos em Python;
- Relatórios de auditoria;
- Bases tratadas;
- Registros de validação dos dados;
- Documentação das etapas de preparação dos dados.
