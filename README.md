# PATHLOG

## Índice

- [Objetivo do Projeto](#objetivo-do-projeto)
- [Equipe](#equipe)
- [Objetivos do Cliente](#objetivos-do-cliente)
- [Fontes de Dados](#fontes-de-dados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Tratamento dos Dados](#tratamento-dos-dados)
- [Product Backlog](#product-backlog)
- [Registro das Sprints](#registro-das-sprints)
- [Principais Resultados](#principais-resultados)
- [Competências Desenvolvidas](#competências-desenvolvidas)

## Objetivo do Projeto

O **PATHLOG** é um projeto de análise da segurança viária nas rodovias brasileiras, com foco em acidentes envolvendo veículos pesados.

O projeto utiliza dados oficiais de acidentes, pessoas, veículos, frota, população e mortes, organizados principalmente entre **2015 e 2025**.

Os dados foram tratados e padronizados utilizando **Python e Google Colab** e posteriormente integrados ao **Power BI** para construção de indicadores, gráficos, filtros e mapas interativos.

O projeto busca identificar padrões, regiões críticas e fatores relacionados aos acidentes, permitindo uma análise mais direcionada da segurança viária.

## Equipe

| Função | Nome |
|---|---|
| Scrum Master | Gustavo de Oliveira |
| Membro | Gustavo Nilfran |
| Product Owner | Arthur Medeiros |
| Membro | Pedro Henrique |

**Orientadores:** Prof. Bastos e Coordenador Marcus Nascimento

## Objetivos do Cliente

Os objetivos e necessidades definidos para o projeto foram utilizados como base para o desenvolvimento das análises e do painel no Power BI.

### Análise dos dados de segurança viária

- Analisar acidentes envolvendo veículos pesados;
- Identificar os principais tipos de veículos envolvidos nos acidentes;
- Analisar a quantidade de pessoas envolvidas nos sinistros;
- Identificar a distribuição dos acidentes por estado, município e região;
- Avaliar os períodos e horários de maior ocorrência;
- Analisar as condições relacionadas aos acidentes, como clima e causas.

### Análise geográfica

- Identificar os locais com maior concentração de sinistros;
- Utilizar latitude e longitude dos acidentes para representar os eventos no mapa;
- Identificar regiões e pontos com maior ocorrência de acidentes envolvendo veículos pesados;
- Permitir a análise geográfica por estado e município.

### Indicadores de segurança viária

- Comparar quantidade de acidentes e mortes;
- Relacionar acidentes com o tamanho da frota;
- Relacionar mortes com a população;
- Analisar indicadores de mortalidade;
- Comparar os resultados entre estados e regiões;
- Identificar diferenças entre o cenário nacional e os cenários estaduais.

### Visualização e consulta

- Desenvolver um painel interativo no Power BI;
- Criar filtros por ano, estado, região e outras características dos acidentes;
- Apresentar indicadores através de cartões, gráficos e mapas;
- Facilitar a identificação de padrões e pontos críticos;
- Organizar as informações de forma clara para apoiar a interpretação dos dados.

## Fontes de Dados

O projeto utiliza dados provenientes de fontes oficiais, incluindo informações relacionadas a:

- **Polícia Rodoviária Federal (PRF)**
- **SENATRAN**
- **DATASUS**
- **IBGE**

Os dados foram organizados para permitir análises entre **2015 e 2025**, respeitando as diferenças de cobertura e características de cada fonte.

## Tecnologias Utilizadas

- Python
- Google Colab
- Power BI
- Microsoft Excel
- GitHub
- Jira Software

## Tratamento dos Dados

O tratamento dos dados foi realizado principalmente em **Python utilizando Google Colab**.

Foram realizadas atividades de:

- Organização dos arquivos;
- Padronização de colunas e categorias;
- Tratamento de dados nulos;
- Validação de registros;
- Padronização de estados e municípios;
- Classificação dos veículos;
- Integração entre diferentes fontes;
- Criação de bases específicas para utilização no Power BI;
- Auditoria dos dados para identificação de inconsistências.

Os arquivos originais foram preservados e os tratamentos realizados em bases derivadas, evitando alterações nos dados de origem.

## Product Backlog

| Rank | Prioridade | User Story | Estimativa | Sprint |
|---:|---|---|---:|---:|
| 1 | Alta | Como analista, quero tratar e validar os dados de acidentes para evitar que inconsistências prejudiquem as análises. | 8 | 1 |
| 2 | Alta | Como gestor de trânsito, quero integrar dados oficiais de acidentes, veículos, população, frota e mortes para analisar a segurança viária. | 8 | 1 |
| 3 | Alta | Como analista, quero organizar os dados de 2015 a 2025 por estado e ano para possibilitar comparações históricas. | 8 | 1 |
| 4 | Alta | Como analista, quero padronizar estados, municípios e categorias para permitir o cruzamento correto entre diferentes fontes. | 5 | 1 |
| 5 | Alta | Como analista de segurança viária, quero identificar os acidentes envolvendo veículos pesados para direcionar a análise ao problema principal do projeto. | 8 | 1 |
| 6 | Alta | Como gestor, quero visualizar indicadores de acidentes, mortes, pessoas e veículos para compreender o cenário geral. | 5 | 1 |
| 7 | Alta | Como desenvolvedor de BI, quero estruturar os relacionamentos entre as tabelas no Power BI para permitir análises integradas. | 8 | 2 |
| 8 | Alta | Como gestor público, quero visualizar uma visão geral dos indicadores de segurança viária para apoiar a tomada de decisões. | 8 | 2 |
| 9 | Alta | Como usuário, quero visualizar os acidentes em um mapa para identificar regiões com maior concentração de sinistros. | 8 | 2 |
| 10 | Alta | Como gestor, quero comparar os indicadores entre os estados para identificar diferenças e regiões prioritárias. | 5 | 2 |
| 11 | Alta | Como usuário, quero aplicar filtros por estado, região e ano para consultar diferentes cenários. | 5 | 2 |
| 12 | Média | Como gestor, quero comparar os indicadores do meu estado com outros estados e com a média nacional. | 5 | 2 |
| 13 | Alta | Como planejador de logística, quero analisar a relação entre veículos pesados e acidentes para identificar padrões relacionados ao transporte de cargas. | 8 | 3 |
| 14 | Média | Como gestor regional, quero comparar os indicadores das regiões brasileiras para identificar desigualdades regionais. | 5 | 3 |
| 15 | Alta | Como responsável pela fiscalização, quero visualizar a concentração de acidentes envolvendo veículos pesados para identificar pontos críticos. | 8 | 3 |
| 16 | Média | Como gestor de infraestrutura, quero analisar a localização dos sinistros para apoiar a identificação de áreas que necessitam de atenção. | 8 | 3 |
| 17 | Alta | Como tomador de decisão, quero transformar os principais problemas encontrados em recomendações para apoiar ações de segurança viária. | 5 | 3 |
| 18 | Alta | Como responsável pelo projeto, quero validar os cálculos, filtros e navegação do Power BI para garantir a confiabilidade do painel. | 5 | 3 |
| 19 | Média | Como usuário, quero uma interface organizada e intuitiva para facilitar a interpretação dos indicadores. | 5 | 3 |
| 20 | Alta | Como responsável pelo projeto, quero documentar os tratamentos, análises e estrutura do projeto para facilitar sua compreensão e manutenção. | 5 | 3 |

## Registro das Sprints

| Sprint | Previsão | Status | Principais atividades |
|---|---|---|---|
| Sprint 01 | 30/09/2026 | Concluída | Levantamento, tratamento, padronização e organização dos dados |
| Sprint 02 | 28/10/2026 | Concluída | Integração das bases e desenvolvimento das análises no Power BI |
| Sprint 03 | 27/11/2026 | Concluída | Refinamento do BI, mapas, indicadores, filtros e validações |
| Feira de Soluções | 03/12/2026 | A fazer | Apresentação do projeto |

## Principais Resultados

Ao longo do desenvolvimento, o projeto resultou em uma estrutura de dados preparada para análise no Power BI, contemplando informações de acidentes, pessoas, veículos, frota, população e mortes.

Também foram desenvolvidas análises voltadas especificamente para os acidentes envolvendo veículos pesados, permitindo observar sua distribuição por estado, município, período, localização e características dos sinistros.

O Power BI foi utilizado como ambiente principal de visualização dos resultados, com indicadores, gráficos, filtros e mapas para facilitar a análise dos dados.

## Competências Desenvolvidas

- Tratamento e análise de dados com Python;
- Utilização do Google Colab;
- Integração de diferentes fontes de dados;
- Modelagem de dados no Power BI;
- Criação de medidas e indicadores com DAX;
- Criação de mapas e visualizações interativas;
- Análise exploratória de dados;
- Validação e auditoria de bases;
- Organização e versionamento de projetos no GitHub;
- Aplicação de metodologias ágeis;
- Trabalho em equipe e divisão de responsabilidades.
