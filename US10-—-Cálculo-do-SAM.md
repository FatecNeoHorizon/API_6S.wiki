## User Story
As a commercial analyst, I want a SAM indicator, to identify the accessible market for the product by region based on technical and regulatory criteria.

## Interpretação
O sistema deve calcular o SAM como subconjunto do TAM onde existe viabilidade técnica e comercial.

## Regras de Negócio
- Aplicar filtros como:
  - faixa de tensão
  - criticidade (DEC/FEC)
  - perdas elevadas
  - critérios regulatórios
- Representa o mercado viável

## Decisões do Cliente
- SAM responde “onde faz sentido vender”

## Dúvidas
- Uso de pesos ou filtros booleanos
- Exibição comparativa com TAM
- Inclusão de versão econômica