

Projeto prático de **Business Intelligence** desenvolvido no **Power BI Desktop** e versionado no formato de Projeto do Power BI (`.pbip`), analisando o histórico, desempenho, fator casa e eficiência ofensiva dos clubes na era dos pontos corridos da Série A.

## 🏗️ Arquitetura e Modelagem de Dados
- **ETL & Power Query:** Tratamento, limpeza de dados nulos, tipagem e criação de chaves substitutas (`Surrogate Keys`).
- **Modelagem Dimensional (Star Schema):**
  - **Tabela Fato:** `fDesempenhoClubePartida` (granularidade por clube e partida).
  - **Tabelas Dimensão:** `dCalendario`, `dClubes`, `dEstadios` e `dTecnicos` (relacionamentos `1:*` unidirecionais).

## 📐 Camada Semântica (DAX) e Governança (RLS)
- **15 Medidas DAX** centralizadas na tabela `_Medidas`, incluindo `Aproveitamento (%)`, `Aproveitamento Visitante (%)`, `Taxa Conversao Chutes (%)`, `Media Gols Marcados`, `Saldo de Gols` e `Indice Indisciplina`.
- **Row-Level Security (RLS):** Implementação de dois perfis de acesso:
  - `Diretoria_Executiva`: Acesso irrestrito a todos os clubes e regiões.
  - `Analista_Regional_Sudeste`: Filtro dinâmico restringindo a visualização apenas aos clubes da região Sudeste (`[Regiao] = "Sudeste"`).

## 📈 Estrutura do Relatório
1. **Visão Geral:** KPIs consolidados, filtros dinâmicos por Ano e Região, ranking de pontuação e evolução histórica da média de gols por temporada.
2. **Eficiência e Mando:** Comparativo de aproveitamento entre Mandante vs. Visitante, análise de dispersão entre conversão de finalizações e pontos conquistados, e tabela detalhada de disciplina e desempenho fora de casa.

## 💡 Principais Insights
- **Fator Casa:** O aproveitamento médio dos clubes jogando como mandante (~58%) é expressivamente superior ao desempenho como visitante (~33%).
- **Representatividade Regional:** Na era dos pontos corridos a partir de 2003, o **Paysandu** foi o único representante da Região Norte a disputar a Série A.
- # Fonte de Dados

* **Nome:** Campeonato Brasileiro de Futebol (Série A)
* **Plataforma / Link:** https://www.kaggle.com/datasets/adaoduque/campeonato-brasileiro-de-futebol
* **Autor / Mantenedor:** Adão Duque (dados públicos compilados de súmulas oficiais da CBF).
* **Licença:** Dados públicos abertos para fins educacionais e analíticos.
* **Arquivos utilizados:** `campeonato-brasileiro-full.csv` (partidas, placares, estádios, técnicos) e `campeonato-brasileiro-estatisticas-full.csv` (posse de bola, chutes, cartões, faltas).
# 📊 Dashboard Analítico - Campeonato Brasileiro Série A (2003–2023)
