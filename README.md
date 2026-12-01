# Projeto Final BI II — Inteligência Esportiva no Campeonato Brasileiro (Série A)

Solução completa de Business Intelligence desenvolvida em Power BI (`.pbip`) aplicando modelagem dimensional (Star Schema), ETL em Power Query, métricas avançadas em DAX, Row-Level Security (RLS) e versionamento em Git.

## Autor
* **Gabriel Martins Borba** (`gabriel.borba@sempreceub.com`)

## Dataset Utilizado
* **Fonte:** [Campeonato Brasileiro de Futebol — Kaggle](https://www.kaggle.com/datasets/adaoduque/campeonato-brasileiro-de-futebol)

## Problema de Negócio
Identificar quais fatores técnicos (volume e precisão de finalizações), disciplinares (cartões) e contextuais (mando de campo e troca de treinadores) determinam o aproveitamento de pontos dos clubes da Série A.

## Principais KPIs Monitorados
* Aproveitamento de Pontos (%)
* Média de Gols Marcados e Sofridos por Jogo
* Taxa de Conversão de Chutes no Alvo (%)
* Índice de Indisciplina por Jogo
* Aproveitamento como Visitante (%)

## Estrutura do Repositório
* `/docs`: Documentação do problema de negócio, KPIs/OKRs, decisões de modelagem e evidências de RLS.
* `/data`: Metadados e link da base pública utilizada.
* `/pbip`: Arquivos do projeto Power BI (`*.pbip`, pastas `.SemanticModel` e `.Report`).
* `/apresentacao`: Apresentação executiva em PDF (`slides.pdf`).

## Como Abrir o Projeto
1. Clone este repositório (`git clone https://github.com/gabrielborba-ux/projeto-bi-brasileirao.git`).
2. Abra o **Power BI Desktop** (versão atualizada com suporte a `.pbip` habilitado).
3. Vá em **Arquivo > Abrir** e selecione o arquivo dentro da pasta `/pbip`.
