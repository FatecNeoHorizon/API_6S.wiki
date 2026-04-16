## 1. User Story
As a data analyst, I want a ranking of regions by energy losses, to identify the most critical areas and support technical and commercial decisions.

---

## 2. Requirements Relacionados
- RF06 — Energy Loss Ranking
- RF03 — Distribution Network Reports
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Objetivo Funcional

Disponibilizar um ranking analítico que permita identificar as distribuidoras ou regiões com pior desempenho operacional da rede elétrica a partir dos indicadores **DEC** e **FEC**, com base nos dados processados da ANEEL.

Na primeira versão, apesar da redação original da história mencionar perdas, a funcionalidade será implementada com foco em **continuidade da rede**, usando **DEC** e **FEC** como indicadores principais de ordenação e leitura operacional.

O objetivo é permitir que o analista identifique rapidamente quais áreas apresentam maior criticidade regulatória e operacional, apoiando decisões técnicas e comerciais.

---

## 4. Interpretação Consolidada

A implementação atual desta história não tratará perdas como métrica principal de ranking.

Com base nos direcionamentos do cliente, a funcionalidade será estruturada como um **ranking direto dos indicadores observados de continuidade da rede**, considerando:

- **DEC** como indicador de duração das interrupções
- **FEC** como indicador de frequência das interrupções

A funcionalidade não utilizará, nesta versão:

- regressão
- machine learning
- score composto
- fórmula de criticidade agregada
- previsão futura

O ranking será uma **ordenação direta dos valores históricos observados** para o período selecionado.

---

## 5. Escopo da Primeira Versão

Esta versão do ranking contempla:

- ranking por **DEC**
- ranking por **FEC**
- exibição dos valores apurados por distribuidora
- exibição das metas regulatórias quando disponíveis
- classificação visual por faixa regulatória
- filtros por período
- busca por distribuidora
- atualização do ranking conforme filtros selecionados

Esta versão **não contempla**:

- ranking por perdas como visão principal
- score combinado DEC + FEC
- previsão de comportamento futuro
- ranking por subestação, circuito ou trecho
- algoritmo de criticidade composta
- inferência estatística ou ML

---

## 6. Regra de Negócio

- O ranking deve ser baseado em indicadores reais da ANEEL.
- Os indicadores principais da funcionalidade são:
  - `DEC`
  - `FEC`
- A ordenação deve ser **decrescente**, de modo que:
  - maior valor = pior desempenho
  - menor valor = melhor desempenho
- Cada distribuidora deve aparecer apenas uma vez por recorte analítico no ranking retornado.
- Os valores devem refletir exclusivamente o período selecionado pelo usuário.
- O sistema não deve somar indevidamente indicadores mensais sem regra explícita.
- O sistema deve usar os valores já consolidados/apurados da base analítica.
- A classificação visual deve considerar a relação entre o valor observado e o limite regulatório correspondente.
- A funcionalidade deve permitir leitura separada de `DEC` e `FEC`.
- Caso ambos sejam exibidos na mesma tabela, a ordenação ativa deve ser aplicada sobre apenas um critério por vez.

---

## 7. Definição Técnica do Cálculo

### 7.1 Unidade de análise
A unidade principal de leitura da primeira versão será:

- `distribuidora`

### 7.2 Métricas principais
As métricas utilizadas serão:

- `dec_apurado`
- `fec_apurado`

### 7.3 Fórmula de ordenação por DEC
```text
RANK_DEC = ORDER BY dec_apurado DESC
```

### 7.4 Fórmula de ordenação por FEC
```text
RANK_FEC = ORDER BY fec_apurado DESC
```

### 7.5 Regra de consolidação por período
A consolidação deverá respeitar o período selecionado e a granularidade disponível na base.

Se a base já fornecer o valor apurado por mês, a aplicação deverá:

- filtrar os meses do período selecionado
- agregar por distribuidora conforme a regra definida para o recorte analítico
- evitar soma indevida de indicadores quando a métrica exigir média, último valor ou consolidação oficial da base

### 7.6 Regra recomendada para primeira versão
Para manter consistência analítica, a primeira versão deve usar:

```text
DEC_PERIODO = AVG(dec_apurado)
FEC_PERIODO = AVG(fec_apurado)
GROUP BY distribuidora
```

Caso a equipe decida usar outro método de consolidação, ele deve ser explícito e único em toda a funcionalidade.

### 7.7 Classificação visual por limite regulatório
A classificação visual deve ser derivada da razão entre valor observado e limite regulatório:

```text
PERCENTUAL_LIMITE_DEC = dec_apurado / meta_dec
PERCENTUAL_LIMITE_FEC = fec_apurado / meta_fec
```

### 7.8 Faixas de classificação
```text
SE percentual <= 0.50 → Conforme
SE percentual > 0.50 E percentual <= 1.00 → Alerta
SE percentual > 1.00 → Crítico
```

---

## 8. Premissas Técnicas do Cálculo

- A base analítica da ANEEL já passou por ETL e normalização.
- Os valores de `DEC` e `FEC` já estão disponíveis em estrutura consultável.
- As metas regulatórias por distribuidora ou unidade equivalente estão disponíveis ou podem ser relacionadas à base.
- O cálculo do ranking será feito sobre a base analítica consolidada.
- O período selecionado deve sempre afetar a consulta.
- O resultado deve ser reprodutível para o mesmo lote de dados e os mesmos filtros.
- O sistema deve considerar apenas o lote ativo de referência.
- A classificação visual depende da existência de meta regulatória válida.

---

## 9. Lógica de Processamento

O processamento do ranking deve seguir o fluxo abaixo:

1. Ler a base analítica consolidada da ANEEL.
2. Filtrar apenas os registros do lote de referência ativo.
3. Aplicar o filtro de período selecionado pelo usuário.
4. Aplicar filtros adicionais informados:
   - distribuidora
   - status
   - estado, se disponível
5. Selecionar os campos mínimos necessários:
   - `distribuidora`
   - `ano`
   - `mes`
   - `dec_apurado`
   - `fec_apurado`
   - `meta_dec`
   - `meta_fec`
   - `lote_importacao`
6. Consolidar os valores por distribuidora para o período selecionado.
7. Calcular o percentual em relação ao limite regulatório.
8. Derivar o status visual de `DEC` e `FEC`.
9. Ordenar os resultados conforme o critério ativo:
   - DEC
   - FEC
10. Retornar os dados estruturados para consumo da API e da interface.
11. Registrar metadados da consulta:
   - período
   - lote
   - data/hora
   - critério de ordenação

---

## 10. Fonte de Dados

Os dados são provenientes da ANEEL e devem ser disponibilizados pela camada analítica após o ETL.

### Fontes lógicas utilizadas
- base de indicadores de continuidade
- base de metas regulatórias
- base de relacionamento da distribuidora
- metadados de lote/importação

### Campos mínimos esperados
- `distribuidora`
- `estado`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `lote_importacao`
- `data_referencia`

---

## 11. Modelo de Dados

### 11.1 Base Analítica de Entrada
Tabela ou coleção analítica de referência para o ranking.

#### Campos utilizados
- `distribuidora`
- `estado`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `lote_importacao`
- `data_referencia`
- `ativo_calculo` ou indicador equivalente de lote válido

### 11.2 Estrutura de Resposta ou Persistência Opcional
Caso a solução persista snapshots do ranking, pode ser utilizada uma estrutura agregada.

#### Sugestão de estrutura: `ranking_continuidade`
- `id`
- `data_calculo`
- `lote_referencia`
- `criterio_ordenacao`
- `periodo_inicio`
- `periodo_fim`
- `filtros_aplicados`
- `resultado_json`
- `status_calculo`

#### Sugestão de estrutura normalizada complementar: `ranking_continuidade_item`
- `id`
- `ranking_id`
- `distribuidora`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `status_dec`
- `status_fec`
- `posicao_dec`
- `posicao_fec`

---

## 12. Persistência e Estratégia de Atualização

O ranking pode ser calculado sob demanda, desde que a performance da base seja adequada ao volume consultado.

### Estratégia recomendada para primeira versão
- cálculo em tempo de consulta
- uso de filtros obrigatórios de período
- possibilidade futura de persistência de snapshots
- leitura sempre baseada no lote analítico ativo

### Vantagens
- flexibilidade analítica
- menor necessidade de pré-processamento inicial
- atualização automática conforme filtros selecionados

### Evolução possível
- persistência de rankings pré-calculados para períodos padrão
- cache por período e critério de ordenação

---

## 13. Endpoints

### 13.1 GET `/analytics/dec-fec-ranking`
Retorna o ranking de distribuidoras por indicador de continuidade.

#### Parâmetros esperados
- `periodo`
- `criterio` (`dec` ou `fec`)
- `distribuidora` (opcional)
- `status` (opcional)
- `estado` (opcional)

#### Resposta esperada
- lista de distribuidoras ranqueadas
- valores de DEC e FEC
- metas regulatórias
- status visual
- período selecionado
- critério de ordenação
- lote de referência

#### Exemplo de resposta
```json
{
  "criterio": "dec",
  "periodo": {
    "inicio": "2025-01-01",
    "fim": "2025-12-31"
  },
  "lote_referencia": "aneel_2026_q1",
  "itens": [
    {
      "posicao": 1,
      "distribuidora": "Distribuidora A",
      "dec_apurado": 18.4,
      "meta_dec": 12.0,
      "fec_apurado": 9.1,
      "meta_fec": 7.0,
      "status_dec": "critico",
      "status_fec": "critico"
    },
    {
      "posicao": 2,
      "distribuidora": "Distribuidora B",
      "dec_apurado": 15.2,
      "meta_dec": 12.0,
      "fec_apurado": 6.4,
      "meta_fec": 7.0,
      "status_dec": "critico",
      "status_fec": "conforme"
    }
  ]
}
```

---

## 14. Requisitos Técnicos da API

- O endpoint deve obrigatoriamente respeitar o período informado.
- O endpoint deve permitir ordenação por `DEC` ou `FEC`.
- O cálculo deve ser determinístico para o mesmo lote e os mesmos filtros.
- O endpoint deve responder com estrutura pronta para a camada de frontend.
- O sistema deve registrar logs técnicos da consulta.
- O sistema deve retornar erro claro quando não houver base processada ou metas regulatórias disponíveis, quando estas forem obrigatórias para classificação.
- O sistema deve permitir futura expansão para ranking por perdas sem quebra de contrato.

### Erros esperados
- `400` quando o período ou critério for inválido
- `404` quando não existirem dados para o filtro informado
- `422` quando os parâmetros forem inconsistentes
- `500` em falha de processamento

---

## 15. Estrutura da Tela

### 15.1 Componentes
A tela deve conter:

- cards de resumo
- gráfico temporal de DEC e FEC
- tabela ranqueada por distribuidora
- indicador visual de status
- filtros e campo de busca

### 15.2 Cards sugeridos
- DEC médio nacional
- FEC médio nacional
- total de distribuidoras conformes
- total de alertas ativos

### 15.3 Tabela principal
| Distribuidora | DEC | Meta DEC | FEC | Meta FEC | Status |
|---|---:|---:|---:|---:|---|

### 15.4 Filtros
- período
- distribuidora
- status
- estado, se disponível
- critério de ordenação

### 15.5 Campo de busca
Permitir busca por:
- nome da distribuidora

### 15.6 Comportamento esperado
- a tabela deve ser ordenável
- a tabela deve ser filtrável
- os filtros devem alterar os dados exibidos
- o gráfico deve refletir o período selecionado
- a busca deve ser dinâmica
- o ranking deve ser reprocessado ao alterar filtros ou critério
- sem filtro adicional, a tela deve exibir o ranking global do período

---

## 16. Classificação Visual

A classificação deve seguir a relação entre valor observado e meta regulatória.

### Faixas
- 🟢 **Conforme**
  - valor até 50% do limite regulatório
- 🟡 **Alerta**
  - valor acima de 50% até 100% do limite regulatório
- 🔴 **Crítico**
  - valor acima de 100% do limite regulatório

### Aplicação
A classificação deve ser calculada separadamente para:
- `DEC`
- `FEC`

Caso a interface use um único campo `Status`, a regra adotada deve ser a pior classificação entre os dois indicadores.

---

## 17. Forma de Apresentação

- ranking em formato de tabela
- badges de status por cor
- gráfico complementar para evolução temporal
- ordenação explícita por DEC ou FEC
- leitura comparativa entre valor observado e meta

---

## 18. Critérios de Aceite

- O sistema deve ordenar distribuidoras pelo maior valor de DEC quando o critério selecionado for DEC.
- O sistema deve ordenar distribuidoras pelo maior valor de FEC quando o critério selecionado for FEC.
- Os valores exibidos devem representar corretamente o período selecionado.
- O sistema não deve somar indevidamente indicadores temporais sem regra definida.
- O sistema deve permitir filtro por período.
- O sistema deve permitir busca por distribuidora.
- O sistema deve exibir metas regulatórias quando disponíveis.
- O sistema deve exibir status visual conforme, alerta ou crítico.
- Ao alterar o período, o ranking deve ser atualizado.
- Ao alterar o critério de ordenação, a lista deve ser reordenada corretamente.
- O endpoint deve retornar os dados com estrutura consistente.
- A tabela deve exibir todos os campos definidos.
- O usuário deve poder ordenar e filtrar a tabela.
- O sistema não deve usar previsão, regressão ou ML nesta versão.
- O ranking deve refletir leitura direta dos indicadores observados na base da ANEEL.

---

## 19. Decisões Consolidadas do Cliente

- O ranking deve ser baseado em dados reais da ANEEL.
- A leitura principal deve focar continuidade da rede.
- DEC e FEC devem ser tratados como indicadores centrais.
- Perdas não técnicas podem aparecer como visão complementar, mas não como ranking principal nesta versão.
- A leitura deve ser direta, sem uso de previsão ou criticidade composta.

---

## 20. Riscos Técnicos Conhecidos

- inconsistência entre metas regulatórias e base observada pode impactar a classificação
- mudanças futuras de unidade analítica podem exigir revisão do ranking
- ausência de metas em parte da base pode comprometer o status visual
- agregação temporal inadequada pode distorcer interpretação de DEC e FEC

---

## 21. Evolução Futura

Evoluções previstas para versões posteriores:

- ranking por perdas não técnicas
- score composto DEC + FEC
- ranking por conjunto elétrico
- ranking por subestação ou trecho
- heatmap integrado ao ranking
- classificação de criticidade mais sofisticada
- projeções ou modelos preditivos

---

## 22. Observações Técnicas Finais

Esta funcionalidade foi estruturada com foco em **leitura direta dos indicadores regulatórios de continuidade**, priorizando simplicidade, clareza analítica e aderência à base já disponível.

A opção por não aplicar modelos estatísticos ou criticidade composta nesta versão reduz ambiguidade interpretativa, facilita a validação com o cliente e cria uma base consistente para evoluções futuras, como heatmap, integração com perdas e camadas adicionais de criticidade.