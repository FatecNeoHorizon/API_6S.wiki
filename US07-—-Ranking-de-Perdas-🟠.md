Sim. A história anterior ficou desalinhada com a tela.

Pelas imagens, essa funcionalidade não é só um “ranking simples”. A tela já define uma estrutura bem mais específica:

- alternância entre abas `DEC / FEC` e `Perdas`
- cards-resumo no topo
- gráfico de evolução temporal
- gráfico de distribuição por status
- tabela ranqueada de distribuidoras
- filtros rápidos de período
- filtro adicional na tabela
- exportação

Então a história precisa ser reescrita considerando **o comportamento real da tela** e não só a ideia geral do ranking.

Abaixo está uma versão evoluída em **Markdown**, já alinhada ao layout mostrado.

```markdown
# US07 — API e Dashboard de Indicadores DEC/FEC e Ranking de Distribuidoras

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

Disponibilizar uma tela analítica de **Indicadores DEC/FEC** que permita ao usuário:

- visualizar indicadores nacionais resumidos de continuidade da rede
- acompanhar a evolução temporal dos indicadores
- visualizar a distribuição das distribuidoras por status regulatório
- consultar um ranking detalhado de distribuidoras com base em **DEC** e **FEC**
- alternar entre a visão de **DEC/FEC** e a visão de **Perdas**

O objetivo da funcionalidade é apoiar a análise operacional da rede elétrica com foco em desempenho regulatório e comparação entre distribuidoras, servindo como base para identificação de regiões mais críticas.

---

## 4. Interpretação Consolidada

Embora a redação original da história mencione “ranking of regions by energy losses”, a interface apresentada e a modelagem atual da funcionalidade mostram que a entrega está centrada em uma **tela de indicadores DEC/FEC**, com apoio de visualizações complementares e uma aba separada para perdas.

A funcionalidade principal da tela é composta por dois contextos:

### 4.1 Aba DEC/FEC
A aba principal apresenta:
- cards de resumo nacional
- gráfico de evolução mensal de DEC e FEC
- gráfico de distribuição por status
- ranking de distribuidoras com DEC, meta DEC, FEC, meta FEC e status

### 4.2 Aba Perdas
A aba secundária apresenta:
- cards de perdas técnicas, perdas não técnicas e perdas totais
- gráfico de evolução de perdas
- possibilidade de expansão futura para ranking específico de perdas

Assim, esta história deve ser entendida como uma funcionalidade de **dashboard analítico com ranking**, e não apenas como um endpoint isolado de ordenação.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- aba **DEC/FEC**
- aba **Perdas**
- filtros rápidos por período:
  - 7 dias
  - 30 dias
  - 90 dias
  - 1 ano
  - personalizado
- cards-resumo da aba ativa
- gráfico temporal da aba ativa
- gráfico de distribuição por status na aba DEC/FEC
- tabela de ranking de distribuidoras
- filtro local da tabela
- exportação dos dados exibidos

Esta versão não contempla:

- machine learning
- score composto de criticidade
- projeção futura
- ranking por trecho, subestação ou conjunto elétrico
- heatmap nesta mesma tela

---

## 6. Regra de Negócio

### 6.1 Aba DEC/FEC
- A análise principal deve usar os indicadores:
  - `DEC`
  - `FEC`
- O ranking deve ser apresentado por **distribuidora**
- A tabela deve exibir:
  - distribuidora
  - DEC observado
  - meta DEC
  - FEC observado
  - meta FEC
  - status
- A ordenação padrão da tabela deve seguir o indicador principal selecionado para a tela
- O status deve refletir a relação entre valor observado e limite regulatório
- DEC e FEC devem ser exibidos conjuntamente na tabela

### 6.2 Aba Perdas
- A aba deve apresentar:
  - perdas técnicas
  - perdas não técnicas
  - perdas totais
- Os valores devem ser comparados com respectivas metas, quando disponíveis
- A aba deve exibir evolução temporal dos indicadores de perdas

### 6.3 Regras gerais
- Todos os dados devem respeitar o período selecionado
- A troca de aba deve atualizar cards, gráficos e métricas exibidas
- O filtro da tabela deve impactar apenas os dados tabulares, sem alterar indevidamente os cards globais, salvo decisão explícita de produto
- A exportação deve respeitar os filtros ativos

---

## 7. Definição Técnica do Cálculo

## 7.1 Unidade de análise
A unidade principal da tabela de ranking será:

- `distribuidora`

## 7.2 Métricas da aba DEC/FEC
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`

## 7.3 Métricas da aba Perdas
- `perdas_tecnicas`
- `perdas_nao_tecnicas`
- `perdas_totais`
- metas correspondentes, quando disponíveis

## 7.4 Cálculo dos cards nacionais da aba DEC/FEC

### DEC médio nacional
```text
DEC_MEDIO_NACIONAL = AVG(dec_apurado)
```

### FEC médio nacional
```text
FEC_MEDIO_NACIONAL = AVG(fec_apurado)
```

### Distribuidoras conformes
```text
DISTRIBUIDORAS_CONFORMES = COUNT(distribuidora WHERE status = "conforme")
```

### Alertas ativos
```text
ALERTAS_ATIVOS = COUNT(distribuidora WHERE status IN ("alerta", "critico"))
```

## 7.5 Cálculo dos cards da aba Perdas

### Perdas Técnicas
```text
PERDAS_TECNICAS = AVG(perdas_tecnicas)
```

### Perdas Não Técnicas
```text
PERDAS_NAO_TECNICAS = AVG(perdas_nao_tecnicas)
```

### Perdas Totais
```text
PERDAS_TOTAIS = AVG(perdas_totais)
```

## 7.6 Regra de classificação visual
A classificação deve ser baseada na razão entre valor observado e meta.

### Fórmulas
```text
PERCENTUAL_DEC = dec_apurado / meta_dec
PERCENTUAL_FEC = fec_apurado / meta_fec
```

### Faixas
```text
SE percentual <= 0.50 → Conforme
SE percentual > 0.50 E percentual <= 1.00 → Alerta
SE percentual > 1.00 → Crítico
```

### Regra do status final da distribuidora
Se a tabela exibir apenas um campo `status`, o sistema deve usar o pior status entre DEC e FEC.

Exemplo:
```text
status_final = pior(status_dec, status_fec)
```

## 7.7 Ordenação do ranking
A tabela deve suportar ordenação por coluna.

Ordenação padrão inicial:
```text
ORDER BY dec_apurado DESC
```

Ordenações alternativas:
```text
ORDER BY fec_apurado DESC
ORDER BY meta_dec ASC|DESC
ORDER BY meta_fec ASC|DESC
```

---

## 8. Premissas Técnicas

- A base da ANEEL já deve estar tratada via ETL
- Os indicadores apurados devem estar disponíveis por distribuidora e período
- As metas regulatórias devem estar disponíveis ou associáveis à distribuidora
- O sistema deve usar apenas o lote analítico ativo
- Os gráficos e cards devem refletir sempre o mesmo recorte temporal selecionado
- O cálculo deve ser determinístico para o mesmo período e lote

---

## 9. Lógica de Processamento

1. Ler a base analítica consolidada.
2. Aplicar filtro de período.
3. Aplicar filtros adicionais, quando informados.
4. Carregar os indicadores da aba selecionada.
5. Para a aba DEC/FEC:
   - calcular cards nacionais
   - calcular série temporal de DEC e FEC
   - calcular distribuição por status
   - montar ranking por distribuidora
6. Para a aba Perdas:
   - calcular cards de perdas
   - calcular série temporal de perdas
   - preparar estrutura de visualização da aba
7. Retornar payload estruturado para a tela.
8. Registrar metadados da consulta:
   - período
   - aba ativa
   - lote de referência
   - data/hora da consulta

---

## 10. Fonte de Dados

Os dados são provenientes da ANEEL e devem ser disponibilizados após ETL.

### Fontes lógicas
- base de indicadores DEC/FEC
- base de metas regulatórias
- base de perdas
- metadados de lote/importação

### Campos mínimos esperados
- `distribuidora`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_tecnicas`
- `perdas_nao_tecnicas`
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
- `perdas_tecnicas`
- `perdas_nao_tecnicas`
- `perdas_totais`
- `lote_importacao`
- `data_referencia`

---

## 12. Endpoints

### 12.1 GET `/analytics/dec-fec-dashboard`
Retorna os dados completos da aba DEC/FEC.

#### Resposta esperada
- cards
- série temporal
- distribuição por status
- ranking de distribuidoras
- período aplicado
- lote de referência

### 12.2 GET `/analytics/losses-dashboard`
Retorna os dados completos da aba Perdas.

#### Resposta esperada
- cards de perdas
- série temporal de perdas
- período aplicado
- lote de referência

### 12.3 GET `/analytics/dec-fec-ranking`
Retorna apenas a tabela de ranking.

#### Resposta esperada
- distribuidora
- DEC
- meta DEC
- FEC
- meta FEC
- status

### 12.4 GET `/analytics/export`
Exporta os dados da aba e período selecionados.

---

## 13. Estrutura da Tela

### 13.1 Navegação interna
A tela deve conter duas abas:
- `DEC / FEC`
- `Perdas`

### 13.2 Barra superior
A tela deve conter:
- filtros rápidos de período
- botão de período personalizado
- botão de exportação

### 13.3 Aba DEC/FEC
Componentes:
- card `DEC Médio Nacional`
- card `FEC Médio Nacional`
- card `Distribuidoras Conformes`
- card `Alertas Ativos`
- gráfico `Evolução DEC/FEC`
- gráfico `Distribuição por Status`
- tabela `Ranking de Distribuidoras`

### 13.4 Aba Perdas
Componentes:
- card `Perdas Técnicas`
- card `Perdas Não-Técnicas`
- card `Perdas Totais`
- gráfico `Evolução das Perdas`

### 13.5 Ranking de Distribuidoras
Colunas:
- Distribuidora
- DEC
- Meta DEC
- FEC
- Meta FEC
- Status

### 13.6 Comportamento esperado
- a troca de aba deve atualizar a tela
- o período selecionado deve afetar cards, gráficos e tabela
- o botão `Filtrar` deve atuar sobre a tabela
- o botão `Exportar` deve respeitar aba e filtros ativos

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
- status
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
- gráfico de rosca para distribuição por status
- tabela analítica com badges de status
- alternância visual entre DEC/FEC e Perdas

---

## 17. Critérios de Aceite

- O sistema deve exibir duas abas: `DEC/FEC` e `Perdas`.
- A aba DEC/FEC deve exibir cards, gráficos e ranking conforme o layout definido.
- A aba Perdas deve exibir cards e gráfico temporal conforme o layout definido.
- O sistema deve atualizar os dados ao trocar o período.
- O sistema deve calcular corretamente os cards nacionais.
- O sistema deve montar corretamente a série temporal.
- O sistema deve classificar distribuidoras em conforme, alerta ou crítico.
- O sistema deve exibir a tabela de ranking com todas as colunas previstas.
- O usuário deve conseguir filtrar e buscar na tabela.
- O botão de exportação deve exportar os dados do contexto ativo.
- Os dados exibidos devem respeitar o lote de referência.
- O sistema não deve usar machine learning ou projeção nesta versão.

---

## 18. Decisões Consolidadas do Cliente

- A análise principal deve focar continuidade da rede via DEC/FEC
- Perdas devem existir como visão complementar
- A leitura deve usar dados reais da ANEEL
- A funcionalidade deve apoiar análise operacional e comercial
- Não deve haver previsão ou criticidade composta nesta primeira versão

---

## 19. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Tela DEC/FEC Indicators | UI | Referência visual da tela de indicadores DEC/FEC | [UI-DESIGN.md#5-decfec-indicators](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#5-decfec-indicators) | Referência validada |
| Tela Perdas | UI | Referência visual da aba de perdas da mesma tela | [UI-DESIGN.md#5-decfec-indicators](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#5-decfec-indicators) | Referência validada |

---

## 20. Riscos Técnicos Conhecidos

- inconsistência entre metas regulatórias e indicadores observados pode afetar o status
- agregação temporal incorreta pode distorcer DEC e FEC
- ausência de metas pode comprometer classificação visual
- a aba Perdas pode exigir refinamento adicional quando houver regra mais formal de ranking

---

## 21. Evolução Futura

- ranking específico de perdas
- score composto DEC + FEC
- ranking por conjunto elétrico
- heatmap integrado à tela
- filtros geográficos mais avançados
- projeções e análises preditivas

---

## 22. Observações Técnicas Finais

A tela apresentada define uma funcionalidade mais ampla do que um ranking isolado. Por isso, esta história foi evoluída para refletir o comportamento real do dashboard, incluindo abas, cards, gráficos, tabela, filtros, exportação e regras de classificação visual.

Essa abordagem deixa a história mais aderente ao artefato de UI e mais útil para backend, frontend e validação funcional.