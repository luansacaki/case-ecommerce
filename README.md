📊 Case — Otimização de Aquisição e Conversão baseada em Dados

📈 Projeto de análise real que aumentou o ROAS de 0,53x para 1,52x ao corrigir a estratégia de aquisição de clientes em um e-commerce
de moda nichada.

🔗 Acesse o Dashboard
https://app.powerbi.com/view?r=eyJrIjoiZGNmMzU1NzItMWM3NS00ZTFkLThiZTUtYzdlNzQ1OTE1MTZjIiwidCI6IjE4MGM4ZWUzLTBlNDYtNDRmMS05YzdiLTczOTliMjAwYWZkMSJ9

📊 Visualizar dashboard interativo

🧩 Contexto

Projeto de análise aplicado a um e-commerce DTC (Direct-to-Consumer) de moda nichada, lançado em 2025.

A operação utilizava tráfego pago via Meta Ads com foco em conversão. A estratégia inicial adotava segmentação ampla, dependente do
criativo e com pixel aberto, sem histórico consistente de eventos de compra.

🎯 Problema Identificado
Alto volume de cliques com baixa conversão em vendas
ROAS de 0,53x — a cada R$1 investido, retornavam R$0,53
CTR elevado (até 4,66%) sem impacto proporcional em receita
Pixel sendo treinado com eventos de baixa intenção (topo de funil)

🔍 Análise Realizada
Foram analisados:

14 relatórios semanais de Meta Ads (fev–mai/2025)
51 pedidos de venda reais (anonimizados)

Cruzamento de dados:
Investimento em anúncios vs faturamento
CTR, CPC e CPM ao longo do tempo
Evolução de audiência e engajamento
Eventos de conversão (pixel)
Distribuição de vendas por produto, variação e região

Ferramentas utilizadas:
Power BI Desktop — modelagem e visualização (modelo estrela com tabela calendário)
Power Query — tratamento e transformação de dados
DAX — métricas como ROAS, Ticket Médio e Faturamento
Excel/CSV — organização inicial dos dados

💡 Hipótese
A segmentação ampla estava atraindo usuários com baixa intenção de compra, gerando volume de cliques sem conversão.

Para melhorar a eficiência, seria necessário controlar a entrada de público e treinar o pixel com dados reais de compra.

✅ Ação Tomada
Segmentação geográfica inicial → controle da qualidade do público
Alteração do objetivo de campanha para conversão → foco em eventos de compra
Ajuste de precificação → padronização baseada em análise de mercado
Planejamento de abertura gradual do pixel → após acúmulo de dados de conversão

📈 Resultado Observado
Métrica	Antes (Fase A)	Depois (Fase B)
ROAS	0,53x	-> 1,52x
Compras/mês	0–1	-> 18
Faturamento médio mensal	R$578,39 -> R$975,74 (+68,7%)
Tamanho da audiência	265 ->	2.040
CTR	4,66%	-> 0,40% – 0,68%

Apesar da redução no CTR, houve aumento significativo na conversão, indicando melhora na qualificação do tráfego.

🧠 Insight Principal

CTR elevado não necessariamente indica eficiência, neste caso, mascarava tráfego desqualificado.

A restrição inicial da segmentação permitiu treinar o pixel com dados de compra real, aumentando a eficiência do funil mesmo com menor
volume de cliques.

⚠️ Limitações
Ruptura de estoque do produto principal durante o pico de crescimento
Interrupção da operação por limitações externas antes da conclusão da reposição

🔐 Observação sobre os dados
Os dados foram tratados e anonimizados para preservar informações comerciais sensíveis, mantendo a estrutura necessária para análise.

🗂️ Dashboard Power BI

O dashboard contém:
Vendas — faturamento, distribuição por produto (anonimizado) e análise geográfica
Anúncios — investimento, CTR e performance de campanhas
Estratégia — análise comparativa e tomada de decisão

👤 Sobre
Projeto desenvolvido por Luan Henrique Saçaki
