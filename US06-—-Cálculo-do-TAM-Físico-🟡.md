```markdown
## 1. User Story
As a commercial analyst, I want to calculate the physical TAM for sensor installation, to size the maximum universe of monitorable points in Brazil.

---

## 2. Requirements Relacionados
- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Objetivo Funcional

Disponibilizar o cálculo do **TAM físico** da solução a partir da base analítica da ANEEL já tratada pelo pipeline de ETL, permitindo ao sistema informar o **total máximo de pontos tecnicamente monitoráveis** para instalação de sensores, sem considerar restrições comerciais, financeiras ou operacionais.

Na primeira versão, o cálculo será implementado usando **conjunto elétrico como unidade base de monitorabilidade**, por ser a menor unidade analítica estável já disponível e consolidada na base atual do projeto.

A funcionalidade faz parte do bloco de **inteligência comercial da Sprint 2**, compondo uma das métricas concretas entregues para apoiar decisões de mercado da Tecsys.

---

## 4. Interpretação Consolidada

O cliente definiu que o TAM físico responde à pergunta:

> “Onde o sensor poderia caber?”

Isso significa que o indicador deve representar o universo técnico total de instalação possível, e não o mercado viável ou comercialmente acessível.

Para a primeira entrega, o projeto adotará **conjunto elétrico** como **proxy técnico de ponto monitorável**. Essa decisão foi tomada para viabilizar a implementação com consistência sobre a base já disponível, evitando dependência imediata de modelagens mais complexas por trechos, subestações ou alimentadores.

Do ponto de vista arquitetural, o cálculo utilizará exclusivamente **dados públicos operacionais da BDGD/ANEEL armazenados no MongoDB**, sem dependência de dados sensíveis ou qualquer interação com a camada de dados protegidos em PostgreSQL.

---

## 5. Escopo da Primeira Versão

Esta versão do TAM físico contempla:

- cálculo com base em **conjuntos elétricos únicos**
- consolidação por **distribuidora**
- exibição do **total geral**
- exibição da **memória resumida do cálculo**
- persistência do resultado agregado
- recálculo sob demanda e após atualização da base
- rastreabilidade por **lote de importação**
- exibição da **data/hora da última carga** e do **identificador da versão do lote**, conforme RNF05

Esta versão **não contempla**:

- TAM econômico
- SAM
- ponderação por criticidade
- dedução por viabilidade operacional
- cálculo multi-granular por alimentador, trecho ou subestação
- aplicação de filtros operacionais com `ARE_LOC`
- aplicação de filtros por `network_type`

---

## 6. Regra de Negócio

- TAM representa o **universo técnico total possível**.
- O cálculo não deve considerar:
  - custo de sensor
  - estratégia comercial
  - restrições regulatórias
  - priorização de mercado
  - viabilidade de venda
- A unidade institucional **distribuidora** não pode ser usada como unidade de contagem do TAM.
- A unidade base da primeira versão é o **conjunto elétrico**.
- Cada conjunto elétrico deve ser contado **uma única vez no total geral**.
- Um conjunto elétrico deve estar vinculado a **uma distribuidora válida** para compor agregações por distribuidora.
- Registros duplicados do mesmo conjunto elétrico devem ser desconsiderados no cálculo agregado.
- Registros com campos complementares ausentes não invalidam automaticamente o conjunto, desde que `id_conjunto_eletrico` esteja presente e válido.
- O resultado por distribuidora corresponde à contagem de conjuntos únicos associados àquela distribuidora.
- O total geral corresponde à contagem global de conjuntos únicos após deduplicação.
- O cálculo do TAM deve operar apenas sobre dados públicos da BDGD/ANEEL armazenados no MongoDB.
- Dados sensíveis mantidos em PostgreSQL não participam da lógica de cálculo.
- O campo `ARE_LOC`, preservado para uso futuro no SAM, não deve influenciar o TAM nesta versão.
- O campo `network_type`, derivado no ETL, não deve ser usado como filtro obrigatório nesta primeira implementação do TAM.

---

## 7. Definição Técnica do Cálculo

### 7.1 Unidade de cálculo
A unidade de cálculo da primeira versão será:

- `id_conjunto_eletrico`

### 7.2 Métrica principal
A métrica principal será:

- quantidade de conjuntos elétricos únicos

### 7.3 Fórmula principal
```text
TAM_FISICO_TOTAL = COUNT(DISTINCT id_conjunto_eletrico)
```

### 7.4 Fórmula por distribuidora
```text
TAM_FISICO_POR_DISTRIBUIDORA =
COUNT(DISTINCT id_conjunto_eletrico)
GROUP BY distribuidora
```

### 7.5 Condição mínima de elegibilidade do registro
Um registro poderá compor o cálculo quando possuir, no mínimo:

- `id_conjunto_eletrico` válido e não nulo
- `distribuidora` válida para consolidação por distribuidora

### 7.6 Regras de deduplicação
Caso existam múltiplas linhas para o mesmo `id_conjunto_eletrico`, o sistema deve considerar apenas **uma ocorrência lógica** no cálculo final.

A deduplicação deve ocorrer antes da agregação final, usando como chave mínima:

```text
id_conjunto_eletrico
```

Caso a base tenha versões ou lotes múltiplos, deve ser considerado apenas o **lote ativo de referência** do cálculo.

### 7.7 Regra de rastreabilidade
Cada cálculo deve estar associado a:

- `lote_referencia`
- `data_calculo`
- `regra_calculo_versao`

A mesma base e o mesmo lote devem produzir sempre o mesmo resultado.

---

## 8. Premissas Técnicas do Cálculo

- A base de entrada já passou por ETL e padronização.
- O identificador do conjunto elétrico já está normalizado.
- O cálculo será feito sobre a base analítica consolidada, e não sobre arquivos brutos da ANEEL.
- O lote de referência do cálculo deve ser explícito.
- O cálculo deve ser reprodutível: a mesma base e o mesmo lote devem gerar o mesmo resultado.
- O processamento deve ser idempotente para o mesmo lote de dados.
- A arquitetura do sistema separa responsabilidades entre bancos:
  - `PostgreSQL` para dados sensíveis
  - `MongoDB` para dados públicos BDGD/ANEEL
- O cálculo do TAM físico deve ser executado apenas sobre coleções do MongoDB.
- O backend será exposto via **FastAPI**, permitindo consumo por frontend React e documentação automática via Swagger.
- O ETL segue o fluxo `extract → transform → load`, com logs por etapa e controle de versão por lote.

---

## 9. Lógica de Processamento

O cálculo deverá seguir o fluxo abaixo:

1. Ler a base analítica consolidada da ANEEL no MongoDB.
2. Filtrar apenas os registros do lote de referência ativo.
3. Selecionar os campos mínimos necessários:
   - `id_conjunto_eletrico`
   - `distribuidora`
   - `estado`
   - `ano`
   - `lote_importacao`
4. Eliminar registros sem `id_conjunto_eletrico`.
5. Deduplicar os registros por `id_conjunto_eletrico`.
6. Calcular o total geral de conjuntos únicos.
7. Calcular a agregação por distribuidora.
8. Persistir o resultado agregado em estrutura própria.
9. Retornar os dados para consumo da API e do dashboard.
10. Registrar metadados do cálculo:
   - data/hora
   - lote de referência
   - filtros aplicados
   - versão da regra de cálculo
11. Disponibilizar para a interface:
   - data/hora da última carga
   - identificador da versão do lote
   - memória resumida do cálculo

---

## 10. Fonte de Dados

Os dados são provenientes da ANEEL e devem ser disponibilizados pela camada analítica após o ETL.

### Arquitetura de armazenamento
- **MongoDB**:
  - dados públicos BDGD/ANEEL
  - base usada no cálculo do TAM
- **PostgreSQL**:
  - credenciais de usuários
  - perfis de acesso
  - dados sensíveis sujeitos à LGPD
  - não participa do cálculo do TAM

### Fontes lógicas utilizadas
- base de indicadores por conjunto elétrico
- base de relacionamento entre conjunto elétrico e distribuidora
- metadados de lote/importação
- coleção `municipalities` / `CONJ`, quando aplicável como base de agregação analítica

### Campos mínimos esperados
- `id_conjunto_eletrico`
- `nome_conjunto_eletrico` ou equivalente
- `distribuidora`
- `estado`
- `ano`
- `lote_importacao`
- `data_referencia`

### Observação
Os campos `network_type` e `ARE_LOC`, preservados no ETL, devem permanecer disponíveis para evolução futura da análise, mas não fazem parte da lógica do TAM físico nesta primeira versão.

---

## 11. Modelo de Dados

### 11.1 Base Analítica de Entrada
Tabela ou coleção analítica de referência para o cálculo.

#### Campos utilizados
- `id_conjunto_eletrico`
- `nome_conjunto_eletrico`
- `distribuidora`
- `estado`
- `ano`
- `lote_importacao`
- `data_referencia`
- `ativo_calculo` ou indicador equivalente de lote válido

### 11.2 Estrutura Agregada de Saída
Tabela ou coleção de persistência do resultado consolidado do TAM.

#### Sugestão de estrutura: `indicadores_tam`
- `id`
- `data_calculo`
- `lote_referencia`
- `regra_calculo_versao`
- `filtros_aplicados`
- `total_tam_fisico`
- `total_por_distribuidora_json`
- `memoria_calculo`
- `status_calculo`

#### Sugestão de estrutura normalizada complementar: `indicadores_tam_distribuidora`
- `id`
- `tam_id`
- `distribuidora`
- `total_conjuntos`
- `data_calculo`

---

## 12. Persistência e Estratégia de Atualização

O resultado do TAM não deve ser recalculado em toda requisição de leitura se já houver resultado válido para o lote atual.

### Estratégia recomendada
- recálculo automático após carga concluída da base
- persistência do agregado
- leitura prioritária do agregado persistido
- recálculo manual sob demanda via endpoint administrativo

### Vantagens
- melhora de performance
- previsibilidade de resultado
- rastreabilidade
- menor custo de processamento na camada de leitura

### Relação com RNF05
Após nova carga de dados, o sistema deve:
- recalcular o TAM quando necessário
- atualizar a data/hora da última carga exibida
- atualizar o identificador do lote de referência exibido na interface

---

## 13. Endpoints

### 13.1 GET `/analytics/tam`
Retorna o último cálculo válido do TAM físico.

#### Resposta esperada
- total geral
- breakdown por distribuidora
- data do cálculo
- lote de referência
- memória de cálculo
- filtros disponíveis ou aplicados
- data/hora da última carga

#### Exemplo de resposta
```json
{
  "total_tam_fisico": 1523,
  "data_calculo": "2026-04-16T10:30:00Z",
  "data_ultima_carga": "2026-04-16T09:45:00Z",
  "lote_referencia": "aneel_2026_q1",
  "memoria_calculo": "TAM calculado com base na contagem de conjuntos elétricos únicos da base analítica ANEEL.",
  "por_distribuidora": [
    {
      "distribuidora": "Distribuidora A",
      "total_conjuntos": 320
    },
    {
      "distribuidora": "Distribuidora B",
      "total_conjuntos": 198
    }
  ]
}
```

### 13.2 POST `/analytics/tam/recalculate`
Executa o recálculo do TAM físico para o lote atual ou para um lote informado.

#### Entrada opcional
```json
{
  "lote_referencia": "aneel_2026_q1",
  "filtros": {
    "estado": "SP"
  }
}
```

#### Saída esperada
- status da execução
- data/hora do cálculo
- lote utilizado
- total recalculado
- resumo da agregação

---

## 14. Requisitos Técnicos da API

- O endpoint de leitura deve responder preferencialmente a partir da estrutura agregada persistida.
- O endpoint de recálculo deve ser restrito a contexto administrativo ou interno.
- O cálculo deve ser determinístico para o mesmo lote.
- O recálculo não deve gerar duplicidade de agregados válidos para o mesmo lote e mesma regra.
- O sistema deve registrar logs técnicos da execução.
- O sistema deve permitir auditoria básica do lote utilizado.
- O endpoint deve retornar erro claro quando não houver base processada disponível.
- A API deve ser implementada em **FastAPI**.
- A rota deve estar documentada automaticamente no Swagger/OpenAPI gerado pelo backend.
- O cálculo deve operar sobre dados carregados no MongoDB, sem dependência da camada PostgreSQL.

### Erros esperados
- `404` quando não existir cálculo disponível
- `409` quando houver recálculo em andamento
- `422` quando o lote informado for inválido
- `500` em falha de processamento

---

## 15. Estrutura de Apresentação

Na primeira versão, o indicador de TAM físico será apresentado como **card no Dashboard principal da plataforma**, e não em uma tela exclusiva.

### 15.1 Componentes previstos
- card principal com total TAM físico
- tooltip ou texto de ajuda com memória resumida do cálculo
- indicador de data de atualização
- indicador de lote de referência
- possibilidade futura de detalhamento por distribuidora

### 15.2 Comportamento esperado
- o card deve exibir o total geral do TAM físico
- o card deve apresentar a data ou lote de referência do cálculo
- ao interagir com o card, o usuário poderá futuramente acessar uma visão detalhada, caso essa funcionalidade seja implementada
- enquanto não houver tela dedicada, a visualização será resumida no dashboard

### 15.3 Evolução prevista
Em versões futuras, o indicador poderá evoluir para uma tela analítica própria com:
- detalhamento por distribuidora
- filtros
- memória de cálculo expandida
- exportação

---

## 16. Memória de Cálculo

O sistema deve exibir de forma explícita:

- definição do indicador
- fórmula usada
- data de execução
- lote utilizado
- regra de negócio aplicada

### Exemplo de texto
> TAM físico calculado como a quantidade de conjuntos elétricos únicos da base analítica da ANEEL, considerando o lote de referência processado e sem aplicação de filtros comerciais ou financeiros.

### Observação
O sistema não exibirá valor financeiro do TAM nesta versão, pois o cliente não forneceu o valor unitário do sensor.

---

## 17. Critérios de Aceite

- O sistema deve calcular o TAM como a contagem de conjuntos elétricos únicos.
- O sistema deve garantir que cada conjunto elétrico seja contado apenas uma vez no total geral.
- O cálculo deve usar `id_conjunto_eletrico` como chave de deduplicação.
- O sistema deve consolidar o resultado por distribuidora.
- O sistema deve exibir o total geral do TAM físico.
- O sistema deve persistir o resultado em estrutura agregada.
- O cálculo deve ser executado após atualização da base ou sob demanda.
- O sistema deve registrar lote e data do cálculo.
- O sistema deve exibir a data/hora da última carga e o identificador do lote.
- O endpoint de leitura deve retornar a memória de cálculo.
- O endpoint de recálculo deve permitir reprocessamento controlado.
- Filtros devem impactar corretamente os resultados exibidos.
- O sistema não deve considerar custo de sensor no cálculo.
- O sistema não deve usar distribuidora como unidade de contagem do TAM.
- Registros duplicados não devem inflar o indicador.
- Registros com dados complementares ausentes podem ser considerados, desde que tenham `id_conjunto_eletrico` válido.
- O cálculo deve usar apenas dados públicos operacionais armazenados no MongoDB.
- A API deve estar disponível via FastAPI com documentação automática.

---

## 18. Decisões Consolidadas do Cliente

- TAM responde à pergunta: “onde o sensor poderia caber?”
- O cálculo não deve usar distribuidoras como unidade de medida.
- O projeto pode usar conjunto elétrico como proxy inicial de ponto monitorável.
- O valor financeiro não será calculado nesta versão.

---

## 19. Riscos Técnicos Conhecidos

- conjunto elétrico é um proxy analítico, não a unidade física ideal final de instalação
- mudanças futuras de granularidade podem exigir revisão da fórmula
- inconsistências de cadastro entre lotes podem afetar deduplicação
- bases incompletas podem reduzir a cobertura do indicador, mesmo sem invalidar o cálculo

---

## 20. Evolução Futura

Evoluções previstas para versões posteriores:

- cálculo por alimentador
- cálculo por subestação
- cálculo por trecho de rede
- composição híbrida multi-granular
- TAM econômico
- comparação TAM x SAM
- regras de elegibilidade mais refinadas por tecnologia de sensor
- uso futuro de `ARE_LOC` como filtro operacional no SAM
- uso futuro de `network_type` para segmentação analítica

---

## 21. Observações Técnicas Finais

A escolha de `conjunto elétrico` nesta versão foi adotada por três razões principais:

- reduzir complexidade de implementação
- garantir entrega dentro da sprint
- manter aderência à base analítica já disponível no projeto

Essa abordagem permite uma primeira entrega tecnicamente consistente, com rastreabilidade, persistência e capacidade de evolução futura para unidades físicas mais próximas da instalação real dos sensores.

A separação arquitetural entre **MongoDB** para dados públicos operacionais e **PostgreSQL** para dados sensíveis reduz acoplamento indevido, simplifica conformidade com LGPD e deixa explícito que o cálculo do TAM pertence exclusivamente à camada analítica pública.

---

## 22. Referência de Artefatos

| Artefato | Descrição | Link | Status |
|---|---|---|---|
| Dashboard principal | Contexto de exibição do card de TAM físico | _inserir link do artefato quando existir_ | Em definição |
| Card TAM no Dashboard | Exibição resumida do indicador TAM físico | N/A | Ainda não desenhado |
| Tela detalhada de TAM | Visão analítica futura do indicador | N/A | Não definida |
```