## 1. User Story
As a data analyst, I want to rank regions based on continuity and loss indicators, so that I can identify the most critical areas and support technical and commercial decisions.

---

## 2. Requirements Relacionados
- RF06 — Energy Loss Ranking
- RF03 — Distribution Network Reports
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Objetivo Funcional

Disponibilizar uma funcionalidade analítica para **classificação e ordenação de distribuidoras/regiões por criticidade**, usando como base principal os indicadores de continuidade da rede **DEC** e **FEC**, com apoio complementar dos indicadores de perdas.

O objetivo da funcionalidade é permitir ao usuário:

- visualizar os indicadores de continuidade da rede
- comparar distribuidoras ou regiões
- classificar automaticamente os registros por nível de criticidade
- ordenar a tabela a partir dessa criticidade
- apoiar decisões técnicas e comerciais sobre onde atuar primeiro

Na primeira versão, a criticidade será calculada a partir de regras analíticas e ordenação dos valores observados, **sem uso de machine learning ou modelos preditivos**.

---

## 4. Interpretação Consolidada

Embora a redação original da história mencione “ranking of regions by energy losses”, a funcionalidade real da sprint está centrada em uma **visão analítica de DEC/FEC**, com perdas como indicador complementar, adicionando uma camada de **criticidade** para melhorar a priorização dos resultados.

A lógica da funcionalidade passa a ser:

- **DEC e FEC** como indicadores principais
- **perdas** como dimensão complementar
- **criticidade** como regra de classificação
- **ranking/sort** como ordenação dos registros mais críticos para os menos críticos

Assim, esta história não deve ser tratada como um ranking puro de perdas, nem apenas como dashboard de continuidade.  
Ela representa uma funcionalidade de **priorização analítica por criticidade**, baseada em continuidade e reforçada por perdas.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- visualização dos indicadores `DEC` e `FEC`
- exibição de perdas como informação complementar
- classificação de cada distribuidora/região por criticidade
- ordenação por criticidade
- ordenação alternativa por DEC, FEC ou perdas
- filtros por período
- tabela analítica com status/criticidade
- série temporal dos indicadores principais
- rastreabilidade por lote e data de carga

Esta versão **não contempla**:

- machine learning
- regressão
- previsão futura
- score estatístico treinado
- heatmap nesta mesma história
- ranking por ativo individual da rede

---

## 6. Regra de Negócio

### 6.1 Indicadores principais
A análise principal deve usar:

- `DEC`
- `FEC`

### 6.2 Indicador complementar
A funcionalidade deve também exibir:

- perdas técnicas e/ou totais, conforme disponibilidade da base

### 6.3 Criticidade
A criticidade deve ser usada como regra de priorização analítica.

Ela deve refletir:

- pior desempenho em `DEC`
- pior desempenho em `FEC`
- perdas elevadas como fator complementar de desempate ou reforço

### 6.4 Ordenação
A tabela deve permitir:

- ordenação padrão por criticidade
- ordenação alternativa por:
  - DEC
  - FEC
  - perdas

### 6.5 Regras gerais
- todos os dados devem respeitar o período selecionado
- cada distribuidora/região deve aparecer uma vez na tabela final
- a criticidade deve ser derivada dos valores observados no período
- a funcionalidade não deve usar previsão ou inferência estatística nesta versão

---

## 7. Definição Técnica do Cálculo

### 7.1 Unidade de análise
A unidade principal da tabela será:

- `distribuidora`

ou, quando aplicável na base consolidada:

- `regiao`

### 7.2 Métricas principais
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`

### 7.3 Métricas complementares
- `perdas_tecnicas`
- `perdas_nao_tecnicas`
- `perdas_totais`

### 7.4 Cálculo dos indicadores principais

#### DEC médio no período
```text
DEC_PERIODO = AVG(dec_apurado)
```

#### FEC médio no período
```text
FEC_PERIODO = AVG(fec_apurado)
```

#### Perdas médias no período
```text
PERDAS_PERIODO = AVG(perdas_totais)
```

### 7.5 Percentual em relação à meta
```text
PERCENTUAL_DEC = dec_apurado / meta_dec
PERCENTUAL_FEC = fec_apurado / meta_fec
```

### 7.6 Classificação base por indicador
```text
SE percentual <= 0.50 → Conforme
SE percentual > 0.50 E percentual <= 1.00 → Alerta
SE percentual > 1.00 → Crítico
```

### 7.7 Regra de criticidade final
A criticidade final deve seguir a pior condição entre os indicadores principais, com perdas como fator complementar.

Exemplo de regra inicial:

```text
SE status_dec = "critico" OU status_fec = "critico" → criticidade = "alta"
SE status_dec = "alerta" OU status_fec = "alerta" → criticidade = "media"
SE status_dec = "conforme" E status_fec = "conforme" → criticidade = "baixa"
```

Refinamento com perdas:
```text
SE criticidade = "media" E perdas_totais acima da média do período → elevar prioridade de ordenação
```

### 7.8 Ordenação padrão
```text
ORDER BY criticidade DESC, dec_apurado DESC, fec_apurado DESC
```

Ou, em versão com score auxiliar:
```text
criticidade_score = peso_dec + peso_fec + peso_perdas
ORDER BY criticidade_score DESC
```

### 7.9 Recomendação de MVP
Para o MVP, a implementação mais simples e estável é:

1. calcular status DEC
2. calcular status FEC
3. definir criticidade final pela pior condição
4. usar perdas como desempate secundário
5. ordenar do mais crítico ao menos crítico

---

## 8. Premissas Técnicas

- a base da ANEEL já deve estar tratada via ETL
- os indicadores `DEC` e `FEC` devem estar disponíveis por distribuidora/região e período
- as perdas devem estar disponíveis como dado complementar
- as metas regulatórias devem estar disponíveis ou associáveis
- o sistema deve usar apenas o lote analítico ativo
- o cálculo deve ser determinístico para o mesmo período e lote
- o backend será implementado em FastAPI
- os dados públicos operacionais devem estar em MongoDB

---

## 9. Lógica de Processamento

1. Ler a base analítica consolidada.
2. Filtrar o lote ativo de referência.
3. Aplicar o período selecionado.
4. Selecionar os campos necessários:
   - distribuidora/região
   - DEC
   - FEC
   - meta DEC
   - meta FEC
   - perdas
   - lote
5. Consolidar os valores por unidade analítica.
6. Calcular DEC e FEC do período.
7. Calcular o status regulatório de DEC e FEC.
8. Calcular a criticidade final.
9. Aplicar perdas como critério complementar de priorização.
10. Ordenar os resultados.
11. Retornar os dados estruturados.
12. Registrar:
   - período
   - lote
   - data/hora
   - regra de criticidade usada

---

## 10. Fonte de Dados

Os dados são provenientes da ANEEL e devem ser disponibilizados após ETL.

### Fontes lógicas
- `distribution_indices`
- `energy_losses_tariff`
- metadados de lote/importação

### Campos mínimos esperados
- `distribuidora`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`
- `lote_importacao`
- `data_referencia`

---

## 11. Modelo de Dados

### 11.1 Base analítica de entrada
Campos utilizados:
- `distribuidora`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`
- `lote_importacao`
- `data_referencia`

### 11.2 Estrutura agregada sugerida
#### `ranking_criticidade`
- `id`
- `data_calculo`
- `lote_referencia`
- `periodo_inicio`
- `periodo_fim`
- `regra_calculo_versao`
- `resultado_json`
- `status_calculo`

#### `ranking_criticidade_item`
- `id`
- `ranking_id`
- `distribuidora`
- `dec_apurado`
- `fec_apurado`
- `perdas_totais`
- `status_dec`
- `status_fec`
- `criticidade`
- `ordem`

---

## 12. Endpoints

### 12.1 GET `/analytics/criticality-ranking`
Retorna o ranking por criticidade.

#### Resposta esperada
- distribuidora/região
- DEC
- meta DEC
- FEC
- meta FEC
- perdas
- criticidade
- período aplicado
- lote de referência

### 12.2 GET `/analytics/criticality-dashboard`
Retorna dados agregados para visualização analítica.

#### Resposta esperada
- cards
- série temporal
- distribuição por criticidade
- ranking principal

### 12.3 POST `/analytics/criticality-ranking/recalculate`
Executa o recálculo do ranking para o lote e período informados.

---

## 13. Estrutura da Tela

### 13.1 Componentes
- cards de resumo
- gráfico temporal de DEC/FEC
- gráfico de distribuição por criticidade
- tabela ranqueada por criticidade

### 13.2 Tabela principal
Colunas:
- Distribuidora
- DEC
- Meta DEC
- FEC
- Meta FEC
- Perdas
- Criticidade

### 13.3 Comportamento esperado
- a tabela deve vir ordenada por criticidade
- o usuário deve poder ordenar por DEC, FEC e perdas
- o período deve afetar todos os componentes
- o filtro deve refinar os dados exibidos
- a exportação deve respeitar filtros e ordenação ativos

---

## 14. Filtros

O sistema deve permitir:

- `7 dias`
- `30 dias`
- `90 dias`
- `1 ano`
- `personalizado`

Filtros adicionais:
- distribuidora
- criticidade
- critério de ordenação

---

## 15. Campo de Busca

O sistema deve permitir busca por:

- nome da distribuidora

A busca deve:
- ser dinâmica
- filtrar os resultados da tabela

---

## 16. Forma de Apresentação

- cards com indicadores resumidos
- gráficos de linha para evolução temporal
- gráfico de distribuição por criticidade
- tabela analítica com badge de criticidade
- perdas apresentadas como coluna complementar de apoio à priorização

---

## 17. Critérios de Aceite

- O sistema deve calcular a criticidade com base em DEC e FEC.
- O sistema deve considerar perdas como fator complementar de apoio.
- O sistema deve ordenar a tabela do mais crítico para o menos crítico.
- O usuário deve poder ordenar por DEC, FEC e perdas.
- O sistema deve respeitar o período selecionado.
- O sistema deve exibir todas as colunas previstas.
- O sistema deve permitir busca e filtro.
- O sistema deve registrar lote e data da carga.
- O sistema não deve usar machine learning ou previsão nesta versão.
- O endpoint deve retornar estrutura consistente para frontend.

---

## 18. Decisões Consolidadas do Cliente

- a análise principal deve focar continuidade da rede via DEC/FEC
- perdas devem existir como visão complementar
- a funcionalidade deve apoiar priorização comercial e técnica
- não deve haver previsão ou criticidade composta por ML nesta primeira versão

---

## 19. Evolução Futura

- score composto formal de criticidade
- heatmap integrado
- ranking por conjunto elétrico
- filtros geográficos mais avançados
- modelos preditivos
- priorização comercial com TAM/SAM

---

## 20. Observações Técnicas Finais

Esta história representa uma funcionalidade de **ranking por criticidade**, com base principal em `DEC` e `FEC`, usando perdas como variável complementar de ordenação e apoio analítico.

Assim, ela fica alinhada com a necessidade da Sprint 2 de priorizar regiões, sem reduzir a funcionalidade a um ranking puro de perdas e sem confundir a história com uma simples tela de indicadores.

---

## 21. Riscos Técnicos Conhecidos

- ausência de uma fórmula final única de criticidade pode gerar variações de interpretação
- agregação temporal inadequada pode distorcer DEC e FEC
- ausência ou inconsistência de metas pode impactar a classificação
- o uso de perdas como critério complementar precisa ser mantido simples no MVP

---

## 22. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Tela DEC/FEC Indicators | UI | Referência visual da tela de indicadores DEC/FEC com ranking e perdas complementares | [UI-DESIGN.md#5-decfec-indicators](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#5-decfec-indicators) | Referência validada |
| Tabela de Ranking por Criticidade | Funcionalidade | Ordenação analítica por criticidade com base em DEC/FEC e perdas | N/A | Em definição |