# US01 — Estrutura da Rede Elétrica

## User Story
As a data analyst, I want to access structural reports of distribution networks, to identify geographic, electrical and structural characteristics of the monitored infrastructure.

## Interpretação
A aplicação deve extrair, estruturar e disponibilizar dados da BDGD da ANEEL permitindo análise da infraestrutura elétrica em múltiplos níveis de granularidade.

A análise não deve se limitar a dados agregados por região, devendo contemplar a malha elétrica, incluindo trechos, circuitos e ativos da rede.

O sistema deve permitir identificar pontos críticos e áreas com potencial para aplicação de sensoriamento.

## Regras de Negócio
- Fonte principal: BDGD da ANEEL
- Deve permitir análise estrutural da rede
- Deve suportar múltiplos níveis de granularidade
- Deve permitir associação com indicadores (DEC, FEC, perdas)
- Deve preservar hierarquia da rede

## Decisões do Cliente
- Produto será entregue como serviço web
- Visualização estrutural é obrigatória
- Deve permitir identificar fragilidades da rede

## Dúvidas
- Forma de visualização (mapa, grafo, tabela)
- Nível de granularidade inicial
- Recorte geográfico (SP ou MG)