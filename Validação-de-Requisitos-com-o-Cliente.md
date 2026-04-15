Este documento registra as principais perguntas realizadas ao cliente durante a fase de levantamento e refinamento dos requisitos do projeto, bem como as respostas obtidas até o momento.
O objetivo é garantir alinhamento entre a equipe de desenvolvimento e o cliente sobre o escopo da solução, as regras de negócio, as prioridades analíticas e as diretrizes para as entregas das sprints.

---

## 1. Modelo de Entrega da Solução

### Pergunta 1 — Formato de disponibilização da solução

A solução deve ser entregue como serviço web, com responsabilidade da equipe pelo desenvolvimento, manutenção evolutiva e suporte técnico, ou o cliente prefere outro modelo de entrega?

### Resposta do cliente

O cliente informou que o modelo de serviço web faz sentido para a fase inicial do projeto, pois simplifica a infraestrutura e facilita a evolução da ferramenta.
Também foi mencionado que, futuramente, poderá ser considerada a instalação da solução nos servidores da Tecsys ou em uma nuvem sob gestão da própria empresa, após validação das etapas do projeto.

---

## 2. Objetivo da Plataforma

### Pergunta 1 — Finalidade principal da solução

Qual é o objetivo principal da plataforma nesta fase inicial do projeto?

### Resposta do cliente

O cliente confirmou que a solução deve permitir ao time de analistas identificar com clareza onde a rede elétrica apresenta maior fragilidade e, a partir disso, apontar melhores oportunidades para atuação comercial.
A plataforma deve apoiar a leitura dos dados públicos das distribuidoras, permitindo análise da estrutura da rede, dos indicadores de continuidade do fornecimento e dos níveis de perdas.

### Interpretação consolidada

A plataforma deve servir como apoio à decisão técnica e comercial, permitindo identificar áreas críticas da rede com potencial de aplicação das soluções da Tecsys.

---

## 3. Escopo Analítico da Primeira Versão

### Pergunta 1 — Tipo de visualização esperada

A primeira versão deve apresentar apenas dados agregados por região ou também deve permitir visualizar a malha da rede e os circuitos elétricos?

### Resposta do cliente

O cliente indicou que não deseja apenas a visão agregada por região.
Também é importante visualizar os trechos da rede elétrica, a malha da rede e os circuitos, pois isso ajuda a entender melhor onde estão os pontos críticos e onde o sensoriamento pode ser aplicado.

### Interpretação consolidada

A primeira versão deve combinar:
- visão analítica agregada por unidade de leitura
- visualização geográfica e estrutural dos trechos da rede

---

## 4. Indicadores Prioritários para Análise

### Pergunta 1 — Quais indicadores devem ser priorizados?

Quais indicadores são mais relevantes para a análise inicial da plataforma?

### Resposta do cliente

O cliente confirmou que os indicadores de continuidade do fornecimento são prioritários, especialmente:
- DEC
- FEC
Esses indicadores são importantes para identificar regiões com problemas de qualidade da rede.
Também foi informado que a análise deve considerar uma segunda perspectiva de aplicação dos sensores, relacionada às perdas não técnicas de energia.

### Interpretação consolidada

A solução deve trabalhar com duas frentes principais de leitura:
- continuidade da rede, com foco em DEC e FEC
- perdas não técnicas, como análise complementar ou secundária

---

## 5. Definição de TAM e SAM

### Pergunta 1 — O que é TAM físico?

O que deve ser considerado como TAM físico para a solução?

### Resposta do cliente

O cliente explicou que o TAM físico responde à pergunta:

**“Onde o sensor poderia caber?”**

Ou seja, representa o número total máximo de pontos onde o sensor poderia ser instalado no Brasil, sem considerar limitações comerciais atuais.

O cliente destacou que o TAM físico não deve ser calculado em número de distribuidoras, pois distribuidora é cliente institucional, e não unidade de instalação.

O TAM físico deve ser medido com base em unidades como:
- número de alimentadores
- número de trechos de rede MT/AT
- número de derivações críticas
- número de linhas de distribuição
- número de subestações ou saídas de alimentador
- número de pontos tecnicamente monitoráveis

### Pergunta 2 — O que é SAM físico?

O que deve ser considerado como SAM físico para a solução?

### Resposta do cliente

O cliente explicou que o SAM físico responde à pergunta:

**“Onde faz sentido e é viável vender?”**

Nesse caso, o cálculo deve considerar filtros como:
- faixa de tensão realmente atendida pelo sensor
- tipo de aplicação em que o sensor gera valor
- regiões ou distribuidoras-alvo
- exigências regulatórias e operacionais
- níveis elevados de DEC, FEC ou perdas

### Pergunta 3 — Como interpretar TAM e SAM econômicos?

### Resposta do cliente

O cliente informou que TAM e SAM econômicos são as representações financeiras desses mercados.

Exemplo:
Se o SAM físico for 100 locais de instalação e cada sensor custar R$ 30.000, então o SAM econômico será R$ 3.000.000,00.

### Interpretação consolidada

- TAM físico representa o mercado técnico total possível
- SAM físico representa o subconjunto viável desse mercado
- TAM e SAM econômicos representam a conversão financeira desses volumes

---

## 6. Coleta e Atualização de Dados da ANEEL

### Pergunta 1 — Forma de ingestão dos dados

A coleta de dados da ANEEL deve ser manual ou automática?

### Resposta do cliente

O cliente indicou que a coleta deve ocorrer automaticamente pelo sistema, para manter as análises atualizadas.

### Pergunta 2 — Frequência de atualização

Com que frequência os dados devem ser atualizados?

### Resposta do cliente

O cliente informou que uma atualização trimestral é suficiente para atender às necessidades da análise.

### Pergunta 3 — Tratamento de dados ausentes

Caso algum ano, região ou conjunto elétrico não possua dados disponíveis, como o sistema deve tratar essa situação?

### Resposta do cliente

O cliente orientou que o sistema deve exibir essas situações como dado faltante ou desatualizado, sem remover o registro da análise.

### Interpretação consolidada

A ingestão deve ser automática, com atualização trimestral, e dados ausentes devem continuar visíveis na análise, sinalizados como faltantes.

---

## 7. Unidade Principal de Leitura Analítica

### Pergunta 1 — Em qual unidade o ranking deve ser construído?

O ranking analítico deve ser apresentado por concessionária, conjunto elétrico, subestação ou outra unidade da rede?

### Resposta do cliente

O cliente indicou que o ranking deve ser realizado principalmente por conjunto elétrico ou região da rede.
Para a primeira versão da tabela analítica, a unidade principal de leitura deve ser o conjunto elétrico, por ser a referência mais natural para cruzamento com os indicadores regulatórios.

### Interpretação consolidada

A unidade principal da primeira versão deve ser o conjunto elétrico.

---

## 8. Critérios de Prioridade no Ranking

### Pergunta 1 — Qual leitura deve ser priorizada?

Entre DEC, FEC e perdas, qual é a prioridade para identificar regiões críticas?

### Resposta do cliente

O cliente orientou que a análise principal deve focar continuidade da rede, representada por DEC e FEC, avaliados em conjunto.

As perdas fazem sentido desde a primeira versão, mas devem aparecer como informação complementar ou opcional, sem se misturar ao ranking principal de continuidade.

### Pergunta 2 — Como interpretar DEC e FEC na oportunidade comercial?

### Resposta do cliente

O cliente explicou que os sensores da Tecsys contribuem tanto para:
- reduzir o tempo de localização de falhas, impactando o DEC
- identificar recorrência de eventos na rede, relacionado ao FEC

Assim, ambos os indicadores são relevantes para identificar oportunidades.

### Pergunta 3 — Como tratar perdas de energia?

Uma região com perdas elevadas, mas DEC e FEC baixos, deve ser considerada oportunidade relevante?

### Resposta do cliente

O cliente informou que os sensores também podem apoiar análises relacionadas a perdas não técnicas, pois conseguem medir fluxo de energia.

Assim, existem duas aplicações principais das soluções:
- melhoria da continuidade da rede
- apoio ao combate a perdas não técnicas

Para a primeira versão, a leitura principal deve continuar sendo continuidade da rede, com perdas como informação complementar.

### Interpretação consolidada

- o ranking principal deve focar continuidade
- DEC e FEC devem ser lidos em conjunto
- perdas devem aparecer como visão complementar

---

## 9. Ordenação e Classificação do Ranking

### Pergunta 1 — Qual deve ser o critério padrão de ordenação?

Na primeira versão, a ordenação deve priorizar:
- maior DEC
- maior FEC
- maior diferença em relação ao limite regulatório

### Resposta do cliente

O cliente indicou que o critério padrão mais adequado é a maior diferença em relação ao limite regulatório, pois isso evidencia melhor onde está a maior criticidade.

Sempre que possível, essa leitura deve considerar DEC e FEC de forma combinada.

### Pergunta 2 — Como classificar visualmente a criticidade?

Existe regra de negócio para considerar uma área próxima do limite regulatório?

### Resposta do cliente

O cliente orientou trabalhar com pelo menos três escalas de classificação, por exemplo:
- acima do limite
- abaixo do limite
- muito abaixo do limite

Também foi sugerida a leitura visual em três níveis:
- 🟢 Dentro do limite
- 🟡 Atenção
- 🔴 Risco regulatório

### Interpretação consolidada

A solução deve usar classificação visual com pelo menos três faixas de criticidade, com destaque claro para situações acima do limite regulatório.

---

## 10. Visualização Geográfica e Mapa

### Pergunta 1 — Qual deve ser a unidade geográfica principal do mapa?

O mapa inicial deve usar como unidade principal:
- estado
- conjunto elétrico
- subestação
- outra geometria da BDGD

### Resposta do cliente

O cliente informou que, para a primeira versão, a unidade geográfica principal deve ser o conjunto elétrico.

### Pergunta 2 — Quais indicadores o mapa deve priorizar?

### Resposta do cliente

Para a primeira versão, o cliente recomenda priorizar:
- DEC
- FEC

Se for viável, perdas podem aparecer como segunda opção de visualização.

### Pergunta 3 — Qual estilo de mapa é esperado?

O cliente espera uma visualização mais próxima de:
- áreas/regiões
- pontos ou bolhas
- manchas de calor
- polígonos por unidade operacional
- trechos da rede elétrica

### Resposta do cliente

O cliente indicou que a visualização mais interessante é aquela mais próxima da rede elétrica e dos trechos de circuito, e não apenas uma divisão abstrata por áreas administrativas.
Também foi compartilhado um exemplo visual de referência mostrando um heatmap aplicado aos trechos da rede.

### Interpretação consolidada

O mapa deve priorizar conjunto elétrico como unidade principal, com leitura visual voltada à infraestrutura real da rede e aos trechos de circuito.

---

## 11. Recorte Geográfico Inicial do Projeto

### Pergunta 1 — O projeto pode começar com recorte regional menor?

Devido à complexidade e ao volume da BDGD nacional, faz sentido iniciar o projeto com um recorte regional para evoluir progressivamente até escala nacional?

### Resposta do cliente

O cliente concordou com a redução do escopo por complexidade, mas sugeriu que o recorte inicial seja mais relevante do que o Vale do Paraíba, propondo:
- todo o estado de São Paulo
- ou todo o estado de Minas Gerais

### Interpretação consolidada

O escopo inicial pode ser reduzido, mas deve priorizar um recorte estadual relevante.

---

## 12. Realinhamento das Entregas das Sprints

### Pergunta 1 — Novo foco da Sprint 2 e Sprint 3

O cliente concorda com o seguinte realinhamento?

**Sprint 2**
- cálculo do TAM físico
- criticidade por equipamentos de rede
- ranking de perdas por tipo de rede
- previsão de mercado com base em DEC/FEC

**Sprint 3**
- cálculo do SAM
- mapa geográfico de calor
- conformidade com LGPD

### Resposta do cliente

O cliente aprovou esse realinhamento.
Também foi aceito que, caso haja tempo, o gerenciamento de usuários seja iniciado como base para a conformidade com LGPD.

### Interpretação consolidada

O realinhamento das sprints foi aprovado e pode ser adotado como referência para o desenvolvimento.

---

## 13. Diretrizes Consolidadas para a Primeira Versão

Com base nas respostas já obtidas com o cliente, a primeira versão da plataforma deve considerar as seguintes diretrizes:

- a solução será disponibilizada inicialmente como serviço web
- o foco principal da plataforma é apoiar decisão técnica e comercial
- a unidade principal de leitura analítica deve ser o conjunto elétrico
- o ranking principal deve focar continuidade da rede, com análise conjunta de DEC e FEC
- perdas não técnicas podem aparecer como coluna opcional ou visão complementar
- a ordenação padrão do ranking deve priorizar a maior diferença em relação ao limite regulatório
- a classificação visual deve trabalhar com pelo menos três níveis de criticidade
- a visualização geográfica deve se aproximar da rede real e dos trechos de circuito
- o TAM físico deve ser calculado com base em unidades reais de instalação da rede
- o SAM físico deve ser calculado a partir do TAM, aplicando critérios de viabilidade
- o projeto pode começar com recorte estadual, preferencialmente SP ou MG
- a ingestão dos dados da ANEEL deve ser automática
- a atualização dos dados pode ocorrer trimestralmente
- dados ausentes devem permanecer visíveis, identificados como faltantes ou desatualizados

---

## 14. Pontos que Ainda Permanecem em Aberto

Apesar dos alinhamentos já realizados, os seguintes pontos ainda precisam ser detalhados:

- definição do recorte inicial exato: SP ou MG
- definição da unidade exata usada na primeira versão do cálculo do TAM
- detalhamento da fórmula ou regra para criticidade
- definição mais precisa do que será chamado de previsão de mercado
- definição dos filtros obrigatórios para o cálculo inicial do SAM
- definição técnica da visualização da malha elétrica na aplicação
- critérios objetivos de performance, estabilidade e aceite
- detalhamento completo do fluxo de usuários e permissões para a etapa de LGPD

---

**Importante:**  
Este documento funciona como registro de validação de requisitos com o cliente e deve ser atualizado sempre que novas respostas forem obtidas ou quando houver mudanças de escopo acordadas entre as partes.
