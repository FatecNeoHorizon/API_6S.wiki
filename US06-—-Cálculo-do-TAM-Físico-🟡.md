# US06 — Cálculo do TAM Físico

## 1. User Story
As a commercial analyst, I want to calculate the physical TAM for sensor installation, to size the maximum universe of monitorable points in Brazil.

---

## 2. Requirements Relacionados
- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline (fonte de dados)

---

## 3. Interpretação Consolidada

O TAM físico representa o número máximo de pontos onde sensores poderiam ser instalados na rede elétrica, sem considerar restrições comerciais.

O cliente definiu que:

> “TAM responde à pergunta: onde o sensor poderia caber?”

O cálculo deve ser baseado em **unidades físicas da rede elétrica**, e não em entidades institucionais como distribuidoras.

Para a primeira versão do sistema, devido à disponibilidade de dados e complexidade de implementação, foi definida a seguinte abordagem:

👉 O TAM será calculado utilizando **conjunto elétrico como unidade de análise**

Essa escolha funciona como um **proxy técnico de ponto monitorável**, permitindo viabilidade imediata do cálculo.

---

## 4. Regra de Negócio

- TAM representa o universo técnico total possível
- Não considerar:
  - custo de sensores
  - viabilidade comercial
  - restrições operacionais
- Não utilizar distribuidoras como unidade de cálculo
- Unidade base:
  - conjunto elétrico
- Cada conjunto elétrico deve ser contado apenas uma vez
- Dados duplicados devem ser ignorados
- Dados incompletos não invalidam o conjunto

---

## 5. Definição do Cálculo

### Fórmula

TAM = COUNT(DISTINCT id_conjunto_eletrico)

---

## 6. Lógica de Processamento

O cálculo deve seguir o fluxo:

1. Ler dados da base analítica (pós-ETL ANEEL)
2. Selecionar registros contendo:
   - id_conjunto_eletrico
   - distribuidora
3. Remover duplicidade por conjunto elétrico
4. Calcular:
   - total geral
   - total por distribuidora
5. Persistir resultado

---

## 7. Fonte de Dados

Os dados são provenientes da ANEEL, coletados via pipeline de ingestão:

- Indicadores DEC/FEC
- Estrutura por conjunto elétrico :contentReference[oaicite:1]{index=1}  

---

## 8. Modelo de Dados

### 8.1 Base Analítica (indicadores)

Campos utilizados:
- id_conjunto_eletrico
- distribuidora
- estado
- ano
- lote_importacao

---

### 8.2 Tabela Agregada (indicadores_tam)

Campos:
- id
- data_calculo
- total_conjuntos
- total_por_distribuidora (JSON)
- lote_referencia

---

## 9. Estrutura da Tela (Dashboard / Relatório)

### 9.1 Componentes

- Card principal:
  - Total TAM
- Tabela analítica:
  - Distribuidora | Total de conjuntos
- Texto explicativo:
  - "TAM baseado em conjuntos elétricos da ANEEL"

---

### 9.2 Filtros

- Distribuidora
- Ano
- Estado (se disponível)

---

### 9.3 Campo de Busca

Permitir busca por:
- nome da distribuidora
- código ou nome do conjunto elétrico

---

### 9.4 Comportamento dos Filtros

- Filtros devem afetar:
  - total exibido
  - breakdown por distribuidora
- Caso nenhum filtro seja aplicado:
  - mostrar total global

---

## 10. Endpoints

### GET /analytics/tam

Retorna:
- total geral
- total por distribuidora
- data do cálculo

---

### POST /analytics/tam/recalculate

Executa recálculo do TAM

---

## 11. Memória de Cálculo

O sistema deve exibir:

- descrição do cálculo
- data de execução
- base utilizada

Exemplo:

"TAM calculado com base na quantidade de conjuntos elétricos únicos da base ANEEL."

⚠️ O sistema não exibirá valor financeiro real, pois o cliente não fornece o custo do sensor.

---

## 12. Critérios de Aceite

O sistema deve calcular o TAM como a contagem de conjuntos elétricos únicos.
O sistema deve garantir que cada conjunto elétrico seja contado apenas uma vez.
O cálculo deve utilizar conjunto elétrico como unidade base.
O sistema deve exibir o total geral de TAM.
O sistema deve apresentar o TAM segmentado por distribuidora.
O resultado deve ser armazenado em estrutura agregada.
O cálculo deve ocorrer após atualização da base.
O sistema deve permitir recálculo via endpoint.
O endpoint deve retornar dados corretamente estruturados.
O TAM deve ser exibido no dashboard.
Filtros devem impactar corretamente os resultados exibidos.
O sistema deve permitir busca por distribuidora ou conjunto elétrico.
O cálculo não deve considerar custo de sensores.
Conjuntos válidos devem ser considerados mesmo com dados ausentes.
O sistema deve registrar data e base do cálculo.

---


## 13. Decisões do Cliente

- TAM responde “onde o sensor poderia caber”
- Não usar distribuidoras como unidade
- Utilizar conjunto elétrico como proxy inicial
- Valor financeiro não será calculado nesta versão

---

## 14. Evolução Futura

- Cálculo por:
  - alimentadores
  - trechos
  - subestações
- TAM econômico
- Modelagem multi-granular

---

## 15. Observações Técnicas

A escolha de conjunto elétrico permite:

- reduzir complexidade
- garantir entrega na Sprint
- manter consistência com a base disponível