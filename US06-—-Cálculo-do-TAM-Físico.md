# US06 — Cálculo do TAM Físico

## 1. User Story
As a commercial analyst, I want to calculate the physical TAM for sensor installation, to size the maximum universe of monitorable points in Brazil.

---

## 2. Objetivo da Funcionalidade
Permitir a mensuração do universo máximo de pontos onde sensores poderiam ser instalados na rede elétrica, utilizando dados públicos da ANEEL.

O cálculo deve servir como base para análises comerciais e estratégicas do produto.

---

## 3. Interpretação
O TAM físico representa o total de pontos tecnicamente monitoráveis da rede elétrica.

Embora o cliente tenha definido diversas possíveis unidades físicas (alimentadores, trechos, derivações, etc.), a primeira versão do sistema adotará:

👉 **conjunto elétrico como unidade padrão**

Assim, o TAM será calculado como a quantidade total de conjuntos elétricos únicos presentes na base.

Essa decisão permite:
- simplificação do cálculo
- uso direto dos dados disponíveis
- consistência analítica inicial

---

## 4. Regra de Negócio

- TAM representa o universo máximo de instalação possível
- Não considerar:
  - restrições comerciais
  - custo de sensores
  - viabilidade operacional
- Não utilizar distribuidoras como unidade de cálculo
- Unidade padrão:
  - conjunto elétrico
- O cálculo deve considerar apenas:
  - registros válidos com id_conjunto_eletrico

---

## 5. Definição do Cálculo

### Fórmula

TAM = COUNT(DISTINCT id_conjunto_eletrico)

---

## 6. Lógica de Processamento

O cálculo deve seguir as etapas:

1. Ler dados da base analítica (pós-ETL)
2. Filtrar registros válidos
3. Extrair campo:
   - id_conjunto_eletrico
4. Remover duplicidades
5. Agrupar dados:
   - total geral
   - total por distribuidora
6. Persistir resultado

---

## 7. Fonte de Dados

Dados provenientes da ANEEL, coletados via ETL:

- Indicadores de continuidade (DEC/FEC)
- Dados estruturados por conjunto elétrico :contentReference[oaicite:1]{index=1}  

---

## 8. Modelo de Dados

### 8.1 Tabela / Coleção: indicadores_energia

Campos relevantes:

- id_conjunto_eletrico
- distribuidora
- estado
- ano
- mes
- dec_apurado
- fec_apurado
- perdas_tecnicas
- perdas_nao_tecnicas
- lote_importacao

---

### 8.2 Tabela / Coleção: indicadores_tam

Tabela agregada para performance

Campos:

- id
- data_calculo
- total_conjuntos
- total_por_distribuidora (JSON)
- lote_referencia

---

## 9. Processo Técnico

### Fluxo:

1. ETL executa ingestão ANEEL  
2. Dados são normalizados  
3. Job de cálculo de TAM é executado  
4. Resultado é persistido  
5. API expõe os dados  
6. Front consome e exibe  

---

## 10. Estratégia de Execução

O cálculo pode ser executado:

- automaticamente após ETL
- manualmente via endpoint

---

## 11. Endpoints

### GET /analytics/tam

Retorna:

- total geral
- total por distribuidora
- data do cálculo

---

### POST /analytics/tam/recalculate

- força recálculo do TAM

---

## 12. Forma de Apresentação (Front-end)

- Card principal:
  - Total de pontos monitoráveis
- Breakdown:
  - por distribuidora
- Tooltip explicativo:
  - "Baseado na quantidade de conjuntos elétricos da ANEEL"

---

## 13. Memória de Cálculo

O sistema deve exibir:

- total de conjuntos considerados
- data do cálculo
- lote utilizado

---

## 14. Critérios de Aceite

* O sistema deve calcular o TAM como a contagem de conjuntos elétricos únicos.
* O sistema deve garantir que cada conjunto elétrico seja contado apenas uma vez.
* O sistema deve utilizar conjunto elétrico como unidade de cálculo.
* O sistema deve retornar o total geral de conjuntos elétricos.
* O sistema deve retornar o total por distribuidora.
* O resultado deve ser armazenado em tabela/coleção agregada.
* O cálculo deve ser executado após o ETL.
* O sistema deve permitir recálculo via endpoint.
* O endpoint deve retornar os dados corretamente.
* O TAM deve ser exibido no dashboard.
* O sistema deve apresentar descrição do cálculo.
* O cálculo não deve considerar custo ou viabilidade.
* Registros com dados incompletos não devem invalidar o conjunto.
* O sistema deve registrar data e lote do cálculo.
* O TAM deve refletir a base atual após atualização.

---

## 15. Decisões do Cliente

- TAM responde: “onde o sensor poderia caber”
- Não utilizar distribuidoras como unidade
- Utilizar conjunto elétrico na primeira versão
- Valor econômico é apenas estimativo

---

## 16. Evolução Futura

- Cálculo por:
  - alimentadores
  - trechos
  - subestações
- TAM econômico
- Multi-granularidade

---

## 17. Observações Técnicas

A escolha de conjunto elétrico como unidade inicial permite:

- reduzir complexidade
- acelerar entrega
- manter consistência com dados disponíveis