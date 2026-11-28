# MVP - PATHLOG

## Objetivo do Projeto

Desenvolver uma solução de análise de segurança viária no Brasil, com foco em acidentes envolvendo veículos pesados, utilizando dados oficiais de acidentes, pessoas, veículos, frota, população e mortes.

O projeto busca integrar e organizar diferentes fontes de dados para permitir a identificação de padrões de acidentes, análise de regiões críticas, comparação entre estados e regiões e visualização dos resultados por meio de dashboards e mapas no Power BI.

A solução também permite relacionar os acidentes com características dos veículos, pessoas envolvidas, localização, período, causas e condições dos sinistros, fornecendo informações para apoiar análises e decisões relacionadas à segurança viária.

## Qual problema resolve?

O projeto resolve a dificuldade de reunir e analisar informações de diferentes fontes sobre acidentes de trânsito em um único ambiente.

Os dados de segurança viária possuem diferentes estruturas, categorias e formas de organização. O tratamento e a integração dessas informações permitem uma visão mais consolidada dos acidentes, principalmente daqueles envolvendo veículos pesados.

Dessa forma, o projeto facilita a identificação de regiões com maior concentração de acidentes, comparação entre estados e análise das características dos sinistros.

## Qual hipótese será validada?

A utilização de dados oficiais tratados, integrados e apresentados por meio de um dashboard interativo permitirá identificar padrões e regiões críticas relacionados aos acidentes de trânsito.

A hipótese é que a organização dessas informações em indicadores, gráficos, filtros e mapas facilite a compreensão do cenário de segurança viária e possibilite análises mais eficientes sobre acidentes envolvendo veículos pesados.

## Qual valor será entregue ao usuário final?

O projeto entrega uma visão consolidada dos acidentes de trânsito no Brasil, com foco na análise de veículos pesados.

O usuário poderá consultar indicadores, aplicar filtros, comparar estados e regiões e visualizar geograficamente os locais dos sinistros.

A solução também permite relacionar os acidentes com informações de frota, população, mortes, pessoas e características dos veículos, facilitando a identificação de padrões e pontos de atenção.

## Descrição da Solução

Desenvolver um dashboard interativo no Power BI para análise da segurança viária brasileira.

A solução integra dados tratados em Python e Google Colab e apresenta as informações por meio de indicadores, gráficos, filtros e mapas.

### Funcionalidades principais incluídas:

- Análise de acidentes envolvendo veículos pesados;
- Análise dos tipos de veículos envolvidos nos sinistros;
- Análise das pessoas envolvidas nos acidentes;
- Comparação de acidentes entre estados;
- Comparação entre regiões brasileiras;
- Análise por ano;
- Análise de causas dos acidentes;
- Análise das condições dos sinistros;
- Visualização geográfica dos acidentes por latitude e longitude;
- Identificação de regiões com maior concentração de sinistros;
- Indicadores relacionados à frota e população;
- Análise de mortes relacionadas aos acidentes;
- Filtros interativos no Power BI;
- Construção de relacionamentos entre diferentes tabelas;
- Validação dos indicadores e cálculos;
- Organização dos dados para utilização no dashboard.

### Limitações conhecidas:

- As análises dependem da disponibilidade e qualidade dos dados oficiais utilizados;
- As diferentes fontes possuem metodologias e coberturas distintas;
- A análise geográfica depende da existência e qualidade das coordenadas dos registros;
- Nem todos os indicadores possuem a mesma cobertura para todos os anos;
- Os dados de diferentes fontes não devem ser interpretados como equivalentes quando possuem metodologias diferentes;
- As análises apresentadas servem como apoio à interpretação dos dados e à tomada de decisão.

## Escopo do MVP

O MVP concentra-se na integração, tratamento e visualização dos principais dados necessários para a análise de segurança viária.

### Entregas principais:

- Tratamento e validação das bases de dados;
- Padronização de estados, municípios e categorias;
- Classificação dos veículos;
- Identificação dos acidentes envolvendo veículos pesados;
- Integração das informações de acidentes, pessoas, veículos, frota, população e mortes;
- Criação do modelo de dados no Power BI;
- Criação de indicadores de segurança viária;
- Desenvolvimento de gráficos e filtros interativos;
- Desenvolvimento do mapa de acidentes;
- Análise dos acidentes por estado, região e período;
- Validação dos cálculos e visualizações.

## Personas / Usuários-Alvo

### Persona 1: Analista de Segurança Viária

Responsável por analisar os dados de acidentes e identificar padrões.

**Necessidades:** consultar acidentes, veículos, pessoas, localização, causas e períodos.

**Dores:** dificuldade em reunir informações de diferentes fontes e comparar os dados de forma rápida.

### Persona 2: Gestor Público

Responsável por acompanhar indicadores e utilizar informações para apoiar decisões relacionadas à segurança viária.

**Necessidades:** comparar estados e regiões, identificar áreas críticas e acompanhar indicadores.

**Dores:** dificuldade em obter uma visão consolidada dos dados de segurança viária.

### Persona 3: Responsável pela Fiscalização

Responsável por analisar a ocorrência dos acidentes e identificar locais que necessitam de maior atenção.

**Necessidades:** visualizar a concentração dos sinistros e identificar regiões críticas.

**Dores:** dificuldade em localizar geograficamente os acidentes e encontrar padrões de concentração.

### Persona 4: Analista de Logística

Responsável por analisar a circulação e participação de veículos pesados nos acidentes.

**Necessidades:** identificar a relação entre veículos pesados e sinistros e comparar diferentes regiões.

**Dores:** dificuldade em encontrar informações consolidadas sobre acidentes envolvendo veículos pesados.

## User Stories — Sprint 3

| Rank | Prioridade | User Story | Estimativa | Sprint |
|---:|---|---|---:|---:|
| 13 | Alta | Como planejador de logística, quero analisar a relação entre veículos pesados e acidentes, para identificar padrões relacionados ao transporte de cargas. | 8 | 3 |
| 14 | Média | Como gestor regional, quero comparar os indicadores das regiões do Brasil, para compreender as diferenças regionais na segurança viária. | 5 | 3 |
| 15 | Alta | Como responsável pela fiscalização, quero visualizar um mapa de concentração de sinistros envolvendo veículos pesados, para identificar pontos críticos. | 8 | 3 |
| 16 | Média | Como gestor de infraestrutura, quero analisar a localização dos sinistros, para identificar áreas que necessitam de atenção. | 8 | 3 |
| 17 | Alta | Como gestor público, quero visualizar os principais padrões encontrados nos dados, para apoiar a análise de segurança viária. | 8 | 3 |
| 18 | Alta | Como tomador de decisão, quero transformar os problemas encontrados em informações estratégicas, para apoiar ações de segurança viária. | 5 | 3 |
| 19 | Alta | Como responsável pelo projeto, quero validar os indicadores e visualizações, para garantir que os resultados apresentados sejam confiáveis. | 8 | 3 |
| 20 | Média | Como responsável pelo sistema, quero documentar os tratamentos, modelos e indicadores utilizados, para facilitar a compreensão e manutenção do projeto. | 5 | 3 |
| 21 | Alta | Como analista de qualidade, quero realizar testes dos cálculos, filtros e navegação, para garantir o funcionamento correto do dashboard. | 5 | 3 |
| 22 | Média | Como usuário da plataforma, quero navegar por uma interface organizada e intuitiva, para facilitar a consulta dos indicadores. | 5 | 3 |
| 23 | Alta | Como integrante do projeto, quero ter um material visual com os principais resultados, para apresentar a solução desenvolvida. | 5 | 3 |

## Entregas da Sprint 3

| Entrega | Status |
|---|---|
| Refinamento do modelo de dados do Power BI | Concluído |
| Validação dos relacionamentos entre as tabelas | Concluído |
| Criação e revisão dos indicadores | Concluído |
| Desenvolvimento dos gráficos de análise | Concluído |
| Implementação dos filtros interativos | Concluído |
| Desenvolvimento e revisão do mapa de acidentes | Concluído |
| Análise de acidentes envolvendo veículos pesados | Concluído |
| Análise das pessoas envolvidas nos acidentes | Concluído |
| Análise por estado e região | Concluído |
| Validação dos cálculos e resultados | Concluído |
| Revisão da navegação do dashboard | Concluído |
| Organização da documentação do projeto | Concluído |

## Critérios de Aceitação

- O dashboard deve apresentar os principais indicadores de segurança viária;
- O dashboard deve permitir analisar acidentes envolvendo veículos pesados;
- Os dados devem poder ser filtrados por ano, estado e região;
- O usuário deve conseguir comparar diferentes estados e regiões;
- O mapa deve permitir visualizar a localização dos acidentes;
- Os indicadores devem utilizar os dados tratados e validados;
- Os relacionamentos entre as tabelas devem funcionar corretamente;
- Os gráficos devem responder aos filtros aplicados;
- Os cálculos apresentados no dashboard devem ser validados;
- A navegação deve ser funcional e organizada;
- As informações apresentadas devem ser compreensíveis para o usuário;
- Os dados originais devem ser preservados durante o processo de tratamento.

## Métricas de Validação

### Qualidade dos dados

- Validação dos arquivos utilizados no projeto;
- Verificação de valores nulos e inconsistências;
- Verificação dos relacionamentos entre as tabelas;
- Validação das categorias e classificações dos veículos;
- Conferência dos indicadores apresentados no Power BI.

### Validação do dashboard

- Funcionamento dos filtros;
- Funcionamento dos gráficos;
- Funcionamento do mapa;
- Funcionamento dos relacionamentos entre as tabelas;
- Conferência dos valores apresentados nos cartões e indicadores;
- Testes de navegação entre as páginas.

### Resultado esperado

A Sprint 3 deve entregar uma versão funcional do dashboard, com os principais indicadores, análises e recursos de interação necessários para demonstrar a solução proposta pelo PATHLOG.

## Próximos Passos

- Finalizar a documentação do projeto;
- Consolidar as evidências das atividades realizadas;
- Revisar os indicadores e visualizações finais;
- Preparar o material de apresentação;
- Realizar a apresentação do projeto na Feira de Soluções;
- Registrar os resultados e aprendizados obtidos durante o desenvolvimento;
- Avaliar possíveis melhorias e evoluções futuras do dashboard.

## Anexos / Evidências

As evidências da Sprint 3 incluem registros do desenvolvimento, validação e utilização do dashboard, além dos arquivos e materiais produzidos durante o projeto.
