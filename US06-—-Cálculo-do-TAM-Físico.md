## User Story
As a commercial analyst, I want to calculate the physical TAM for sensor installation, to size the maximum universe of monitorable points in Brazil.

## Interpretação
O sistema deve calcular o TAM físico como o total de pontos tecnicamente monitoráveis da rede elétrica.

O cálculo deve considerar unidades físicas da rede e não entidades institucionais.

## Regras de Negócio
- Não utilizar distribuidoras como unidade
- Considerar:
  - alimentadores
  - trechos de rede
  - derivações
  - linhas de distribuição
  - subestações
- Representa o universo máximo de instalação

## Decisões do Cliente
- TAM responde “onde poderia caber”
- Unidade de análise é física
- Baseado na estrutura da rede

## Dúvidas
- Unidade inicial de cálculo
- Combinação de unidades
- Forma de exibição (total, por estado, por tipo)