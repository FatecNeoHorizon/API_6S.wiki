## User Story
As a data analyst, I want the system to expose quality data (DEC, FEC, losses), to evaluate electrical grid performance by region and period.

## Interpretação
O sistema deve apresentar indicadores regulatórios da ANEEL para análise da rede elétrica em duas dimensões principais:
- Continuidade (DEC e FEC)
- Perdas (técnicas, não técnicas e financeiras)

Essa funcionalidade sustenta as principais análises do produto, tanto técnicas quanto comerciais.

## Regras de Negócio
- Dados apresentados por período, região e conjunto elétrico
- DEC e FEC são indicadores principais
- Perdas são análise complementar obrigatória
- Dados ausentes devem ser mantidos como null
- Permitir comparações entre regiões

## Decisões do Cliente
- Prioridade para DEC e FEC
- Perdas não técnicas como segunda frente de valor
- Comparação entre regiões é essencial

## Dúvidas
- Indicador principal na interface
- Granularidade inicial
- Inclusão de perdas na Sprint 1