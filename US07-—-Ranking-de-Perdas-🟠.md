## 1. User Story
As a data analyst, I want a ranking of regions by energy losses, to identify the most critical areas and support technical and commercial decisions.

---

## 2. Requirements Relacionados
- RF06 — Energy Loss Ranking
- RF03 — Distribution Network Reports

---

## 3. Interpretação Consolidada

O sistema deve apresentar um ranking de distribuidoras com base nos indicadores de continuidade da rede elétrica (DEC e FEC), permitindo identificar regiões com pior desempenho operacional.

Apesar da definição inicial mencionar perdas, a implementação atual da funcionalidade considera:

- Ranking baseado em **DEC e FEC**
- Exibição separada por indicador
- Sem cálculo de criticidade composta

O ranking representa uma **ordenação direta dos valores observados**, sem uso de modelos estatísticos ou projeções.

---

## 4. Regra de Negócio

- O ranking deve ser baseado em:
  - DEC (duração)
  - FEC (frequência)
- Não utilizar:
  - médias compostas
  - modelos de criticidade
  - regressões ou ML
- A ordenação deve ser:
  - decrescente (maior valor = pior posição)
- Cada distribuidora aparece apenas uma vez no ranking
- Os valores devem refletir:
  - período selecionado pelo usuário

---

## 5. Fonte de Dados

Os dados utilizados são provenientes da ANEEL, processados via ETL:

- DEC apurado
- FEC apurado
- Distribuidora
- Ano e mês :contentReference[oaicite:0]{index=0}  

---

## 6. Modelo de Dados

### 6.1 Tabela / Coleção: indicadores_energia

Campos utilizados:

- distribuidora
- ano
- mes
- dec_apurado
- fec_apurado
- lote_importacao

---

## 7. Lógica de Processamento

O cálculo do ranking deve seguir:

1. Selecionar período definido pelo usuário
2. Filtrar registros por período
3. Agrupar por distribuidora
4. Calcular valores:
   - DEC por mês (sem agregação total)
   - FEC por mês
5. Ordenar resultados:
   - maior DEC primeiro
   - maior FEC primeiro
6. Retornar lista ordenada

---

## 8. Estrutura da Tela

### 8.1 Aba DEC/FEC

A tela deve conter:

- Cards:
  - DEC médio nacional
  - FEC médio nacional
  - Distribuidoras conformes
  - Alertas ativos

- Gráfico:
  - evolução mensal de DEC e FEC

- Ranking:

| Distribuidora | DEC | Meta DEC | FEC | Meta FEC | Status |

---

### 8.2 Comportamento do Ranking

- A tabela deve ser:
  - ordenável
  - filtrável
- Deve exibir:
  - valores por período
  - status visual

---

## 9. Filtros

O sistema deve permitir:

- seleção de período:
  - 7 dias
  - 30 dias
  - 90 dias
  - 1 ano
  - personalizado
- filtro por distribuidora
- filtro por status

---

## 10. Campo de Busca

O sistema deve permitir busca por:

- nome da distribuidora

A busca deve:

- ser dinâmica
- filtrar os resultados da tabela

---

## 11. Classificação Visual (Status)

A classificação deve seguir regra baseada em limite regulatório:

- 🟢 Conforme:
  - valor abaixo do limite =< 50%
- 🟡 Alerta:
  - valor próximo do limite > 50% =>100%
- 🔴 Crítico:
  - valor acima do limite > 100%

Essa classificação deve ser aplicada separadamente/conjunto para:

- DEC
- FEC

---

## 12. Endpoints

### GET /analytics/dec-fec-ranking

Retorna:

- lista de distribuidoras
- valores de DEC e FEC
- status
- período selecionado

---

## 13. Forma de Apresentação

- Ranking em formato de tabela
- Status exibido como badge:
  - verde (conforme)
  - amarelo (alerta)
  - vermelho (crítico)
- Gráficos complementares para análise temporal

---

## 14. Critérios de Aceite

### CA01 — Ranking por DEC
O sistema deve ordenar distribuidoras pelo maior valor de DEC.

---

### CA02 — Ranking por FEC
O sistema deve ordenar distribuidoras pelo maior valor de FEC.

---

### CA03 — Sem agregação indevida
Os valores devem representar o período selecionado, sem soma indevida.

---

### CA04 — Aplicação de filtros
Os filtros de período devem impactar os dados exibidos.

---

### CA05 — Campo de busca
O sistema deve permitir busca por distribuidora.

---

### CA06 — Classificação visual
O sistema deve exibir status conforme, alerta ou crítico.

---

### CA07 — Atualização dinâmica
Ao alterar o período, o ranking deve ser atualizado.

---

### CA08 — API funcional
O endpoint deve retornar os dados corretamente.

---

### CA09 — Exibição correta
A tabela deve exibir todos os campos definidos.

---

### CA10 — Ordenação
O usuário deve poder ordenar a tabela.

---

## 15. Decisões do Cliente

- Ranking baseado em dados reais (ANEEL)
- Sem uso de previsão
- Sem cálculo de criticidade composta
- Foco em leitura direta dos indicadores

---

## 16. Observações Técnicas

- A funcionalidade utiliza dados históricos dos últimos 5 anos
- A análise é temporal e comparativa
- A base prepara evolução futura para:
  - heatmap
  - análise de criticidade
  - integração com perdas