# Arquitetura e Decisões de Modelagem Dimensional (Star Schema)

## 1. Visão Geral do Modelo
O dataset bruto do Campeonato Brasileiro apresenta os dados no formato horizontal ("1 linha = 1 partida", com colunas separadas para `mandante` e `visitante`). Para viabilizar análises comparativas por clube, agregações temporais e regras simples de Row-Level Security (RLS), aplicamos uma transformação de **unpivot / append estrutural no Power Query**, mudando a granularidade para **1 linha por Clube por Partida**.

## 2. Granularidade da Tabela Fato
* **Tabela Fato (`fDesempenhoClubePartida`):** Cada registro representa a participação e as estatísticas de **um clube em uma partida específica** (logo, cada partida oficial gera 2 registros: um na visão do mandante e outro na visão do visitante).
* **Justificativa:** Essa granularidade evita a duplicação de medidas DAX (como ter que criar `Gols Mandante` e `Gols Visitante` separadamente) e permite filtrar qualquer indicador por `Clube`, `Mando de Campo` ("Mandante" ou "Visitante") ou `Região` usando uma única chave estrangeira.

## 3. Tabelas Dimensão
* **`dCalendario` (Dimensão Tempo):** Criada via DAX/Power Query cobrindo de 01/01/2003 a 31/12/2024, contendo `Data`, `Ano`, `Mes`, `NomeMes`, `Trimestre`, `DiaSemana` e `AnoMes`. Marcada oficialmente como Tabela de Data.
* **`dClubes` (Dimensão Clube):** Cadastro único dos clubes participantes, enriquecido com `Estado (UF)` e `Regiao` (Sudeste, Sul, Nordeste, Centro-Oeste, Norte) para suportar análises geográficas e o RLS.
* **`dEstadios` (Dimensão Arena/Estádio):** Cadastro único dos estádios onde as partidas foram realizadas (`SK_Estadio`, `Nome_Estadio`).
* **`dTecnicos` (Dimensão Comissão Técnica):** Cadastro único dos treinadores que comandaram as equipes (`SK_Tecnico`, `Nome_Tecnico`).

## 4. Relacionamentos e Cardinalidade
* Todos os relacionamentos seguem o padrão **1 para Muitos (`1:*`)**, partindo das dimensões (`dCalendario`, `dClubes`, `dEstadios`, `dTecnicos`) para a fato (`fDesempenhoClubePartida`), com **direção de filtro cruzado única**.
* Foram geradas **chaves substitutas (Surrogate Keys)** numéricas (`SK_Clube`, `SK_Estadio`, `SK_Tecnico`) no Power Query para garantir integridade referencial e melhor compressão no motor VertiPaq.

## 5. Segurança em Nível de Linha (RLS)
Foram configurados 2 papéis (Roles) no Power BI Desktop:
1. **`Diretoria_Executiva`:** Sem filtro restritivo (`TRUE()`), visualiza todos os clubes e regiões do campeonato.
2. **`Analista_Regional_Sudeste`:** Filtro DAX aplicado na tabela `dClubes` com a expressão `[Regiao] = "Sudeste"`, restringindo visualizações e cálculos apenas aos clubes da região Sudeste.
