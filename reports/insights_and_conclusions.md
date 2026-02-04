# Conclusões - Respostas às Perguntas de Negócio

### 1. Qual é a taxa geral de churn dos clientes?

A análise mostrou que a taxa geral de churn é de aproximadamente 57%,
indicando que uma parcela relevante da base de clientes cancela o serviço.

Esse valor serve como referência para monitoramento contínuo e definição
de metas de retenção.

### 2. Clientes com menor tempo de assinatura cancelam mais?

Não.

Clientes com menor tempo de assinatura não apresentam maior incidência
de churn. Os boxplots indicam que a mediana de tenure dos clientes que
cancelaram é similar a dos clientes ativos.

### 3. Existe relação entre nível de uso do serviço e churn?

Sim.

A análise do boxplot de uso médio semanal mostrou que clientes que realizaram churn
apresentam menor engajamento com o serviço em comparação aos clientes ativos.
A mediana de horas de uso semanal é menor no grupo churn, indicando menor percepção
de valor do produto ao longo do tempo.

### 4. O valor mensal da assinatura influencia o churn?

Não.

O boxplot do valor mensal da assinatura apresenta distribuições muito semelhantes
entre clientes churn e não churn, com medianas praticamente iguais.
Isso indica que o preço, isoladamente, não é um fator determinante para o cancelamento.

### 5. Falhas de pagamento influenciam o churn?

Sim.

Os clientes que cancelaram o serviço apresentam uma quantidade maior de falhas
de pagamento, com mediana superior em relação aos clientes que não churnaram.
Isso sugere que problemas financeiros ou operacionais no processo de cobrança
estão associados ao cancelamento do serviço.

# Principais Insights

Com base na análise exploratória, o churn está fortemente associado a:
- Baixo uso do serviço (baixo engajamento)
- Maior número de falhas de pagamento
- Maior volume de tickets de suporte

Por outro lado, o valor mensal da assinatura não apresentou impacto relevante
no comportamento de churn.