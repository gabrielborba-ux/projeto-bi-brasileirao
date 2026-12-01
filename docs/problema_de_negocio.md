# Definição do Problema de Negócio

## 1. Contexto Organizacional
Atuaremos como a equipe de Business Intelligence e Inteligência Esportiva de uma **Sociedade Anônima do Futebol (SAF) da Série A do Campeonato Brasileiro**. Em um campeonato de pontos corridos de alta competitividade, decisões sobre manutenção de comissão técnica, planejamento logístico e metas de pontuação por turno impactam diretamente a premiação financeira e a classificação para torneios continentais (CONMEBOL Libertadores e Sul-Americana).

## 2. Problema de Negócio
> **"Quais fatores técnicos, disciplinares e contextuais (fator mando de campo, eficiência ofensiva, troca de treinadores e índice de cartões) mais impactam o aproveitamento de pontos dos clubes ao longo dos turnos da Série A do Campeonato Brasileiro?"**

## 3. Stakeholders
* **Diretoria Executiva / CEO da SAF:** Acompanhamento macro de aproveitamento de pontos, projeção de pontuação final (G-4 / G-6 / Z-4) e estabilidade das comissões técnicas.
* **Diretoria de Futebol e Comissão Técnica:** Análise de desempenho ofensivo/defensivo, conversão de finalizações e impacto disciplinar (cartões amarelos e vermelhos).
* **Departamento de Análise de Desempenho (Scouting e Inteligência):** Estudo detalhado por adversário, desempenho como mandante vs. visitante e histórico em estádios específicos.

## 4. Hipóteses Iniciais
1. **Fator Mando de Campo:** Clubes mandantes conquistam mais de 60% dos pontos disputados, porém essa vantagem varia significativamente conforme a região geográfica e o estádio utilizado.
2. **Eficiência vs. Volume Ofensivo:** Equipes com maior volume de finalizações totais não necessariamente lideram o aproveitamento; a taxa de conversão (chutes no alvo convertidos em gols) possui correlação direta superior com a permanência no G-4.
3. **Impacto Disciplinar e Troca de Comando:** Partidas com expulsões (cartões vermelhos) reduzem drasticamente a taxa de vitórias da equipe punida, e trocas frequentes de treinadores na mesma edição não geram ganho sustentado de aproveitamento após as primeiras 5 rodadas.

## 5. Critérios de Sucesso
* Consolidar o histórico de partidas da Série A em um modelo dimensional (Star Schema) íntegro e performático.
* Disponibilizar um painel executivo interativo que permita filtrar qualquer edição, clube, mando de campo e turno em menos de 2 segundos.
* Garantir governança de acesso via Row-Level Security (RLS) separando a visão global da Diretoria da visão segmentada por região/clube.
