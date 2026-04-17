## 1. User Story
As an administrator, I want the system to register essential consent, access and administrative events, so that the platform starts complying with LGPD traceability and audit requirements.

---

## 2. Requirements Relacionados
- RF10 — LGPD Compliance
- RF07 — User and Profile Management

---

## 3. Objetivo Funcional

Implementar a base inicial de conformidade com LGPD para autenticação, consentimento, rastreabilidade e proteção de dados sensíveis, garantindo que os principais eventos da camada sensível da aplicação sejam registrados de forma segura, auditável e consistente com a legislação.

Esta história cobre:

- registros mínimos de auditoria
- rastreabilidade de login
- rastreabilidade de aceite de termos
- rastreabilidade de ações administrativas críticas
- proteção de campos sensíveis em logs
- preparação para direitos do titular e compliance futuro

A funcionalidade deve servir como fundação para aprofundamento da LGPD na Sprint 3.

---

## 4. Interpretação Consolidada

Esta história não representa ainda a conformidade total com LGPD, mas sim a **base estrutural mínima** para garantir que a aplicação já opere com princípios de:

- segurança
- prevenção
- transparência
- responsabilização
- rastreabilidade

Com a arquitetura já definida, a aplicação possui uma separação clara entre:

- **PostgreSQL** para dados sensíveis
- **MongoDB** para dados públicos da ANEEL/BDGD

Isso reduz a superfície de risco e facilita a implantação das regras iniciais de compliance.

A funcionalidade deve assegurar que eventos relacionados a dados sensíveis sejam rastreáveis e não possam ser adulterados de forma indevida.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- registro de logs básicos de autenticação
- registro de aceite de termos
- registro de ações administrativas críticas
- proteção de dados pessoais em logs
- separação arquitetural entre dados públicos e dados sensíveis
- retenção inicial e preservação de trilha de auditoria
- preparação estrutural para anonimização e revogação futura

Esta versão **não contempla**:

- painel completo de LGPD
- gestão completa dos direitos do titular pela interface
- automação completa de revogação e portabilidade
- ROPA completo com interface operacional
- auditoria de todos os eventos do sistema
- criptografia avançada customizada fora do padrão definido pela arquitetura

---

## 6. Regras de Negócio

- Toda ação relevante sobre dados sensíveis deve ser registrada.
- O sistema deve registrar no mínimo:
  - login
  - falha de autenticação relevante
  - aceite de termos
  - criação de usuário
  - edição de usuário
  - alteração de status
  - remoção lógica/anônima
  - criação e publicação de termos
- Logs devem conter:
  - ator
  - ação
  - entidade
  - identificador da entidade
  - resultado
  - data/hora
- O histórico de consentimento deve ser imutável.
- Os logs de auditoria não devem ser alterados retroativamente.
- Dados sensíveis não devem ser expostos em texto puro nos logs.
- A retenção de logs deve seguir a política mínima definida pela equipe e pela arquitetura.
- O sistema deve preparar suporte futuro aos direitos previstos no Art. 18 da LGPD.

---

## 7. Regras de LGPD Aplicáveis

A implementação deve refletir os princípios do Art. 6 da LGPD:

- finalidade
- adequação
- necessidade
- livre acesso
- qualidade dos dados
- transparência
- segurança
- prevenção
- não discriminação
- responsabilização

### Aplicações práticas nesta história
- dados coletados apenas para autenticação e controle de acesso
- armazenamento apenas dos campos necessários
- dados reais apenas em produção
- dados sintéticos em desenvolvimento/homologação
- consentimento registrado de forma imutável
- logs sensíveis protegidos
- rastreabilidade mínima garantida

---

## 8. Direitos do Titular Preparados por Esta História

A história deve preparar a base para suportar futuramente:

- acesso aos próprios dados
- correção de dados
- anonimização/exclusão lógica
- revogação de consentimento
- informação sobre políticas aceitas
- exportação por camada de aplicação

### Observação
Nem todos esses fluxos precisam estar expostos em tela nesta sprint, mas a modelagem e os registros devem deixar esse caminho preparado.

---

## 9. Definição Técnica

### 9.1 Separação entre bancos
- `PostgreSQL`:
  - usuários
  - credenciais
  - consentimentos
  - logs sensíveis
  - políticas e versões
- `MongoDB`:
  - dados públicos da ANEEL/BDGD

### 9.2 Consentimento
O consentimento deve ser registrado como evento imutável.

Estruturas previstas:
- versão da política
- cláusulas da política, quando aplicável
- log de consentimento

### 9.3 Proteção de campos sensíveis
Campos sensíveis devem seguir a estratégia definida pela arquitetura:

- `PASSWORD_HASH`:
  - hash seguro
  - nunca em texto puro
- `EMAIL_ENC`:
  - valor protegido/criptografado
- `EMAIL_HASH`:
  - busca sem exposição do valor
- `SOURCE_IP`:
  - mascarado
- `DETAILS` em logs:
  - protegido/criptografado, quando aplicável

### 9.4 Audit trail
Toda trilha de auditoria deve registrar:

- quem executou a ação
- qual ação foi feita
- qual entidade foi afetada
- qual resultado ocorreu
- quando ocorreu
- de onde ocorreu, quando aplicável

### 9.5 Imutabilidade
- logs devem ser tratados como append-only
- consentimentos devem ser append-only
- atualizações e exclusões em estruturas de auditoria devem ser bloqueadas ou evitadas pela regra de implementação

---

## 10. Estruturas de Dados Sugeridas

### 10.1 `TB_LOG`
Campos mínimos:
- `ID`
- `USER_ID`
- `ACTION`
- `ENTITY`
- `ENTITY_ID`
- `RESULT`
- `SOURCE_IP`
- `USER_AGENT`
- `DETAILS`
- `CREATED_AT`

### 10.2 `TB_POLICY_VERSION`
Campos mínimos:
- `ID`
- `POLICY_TYPE`
- `VERSION`
- `FULL_CONTENT`
- `STATUS`
- `CREATED_AT`

### 10.3 `TB_POLICY_CLAUSE`
Campos mínimos:
- `ID`
- `POLICY_VERSION_ID`
- `CLAUSE_CODE`
- `CONTENT`
- `MANDATORY`

### 10.4 `TB_CONSENT_LOG`
Campos mínimos:
- `ID`
- `USER_ID`
- `POLICY_VERSION_ID`
- `CLAUSE_ID`, quando aplicável
- `ACTION_TYPE` (`ACCEPTANCE` / `REVOCATION`)
- `SOURCE_IP`
- `CREATED_AT`

---

## 11. Lógica de Processamento

1. Identificar ação sensível executada pelo sistema.
2. Coletar os metadados mínimos do evento.
3. Aplicar proteção aos campos sensíveis:
   - mascaramento
   - criptografia, quando aplicável
4. Persistir o evento em estrutura append-only.
5. Garantir que o evento permaneça disponível para rastreabilidade futura.
6. No caso de consentimento:
   - registrar novo evento sem alterar histórico anterior
7. No caso de exclusão lógica:
   - registrar a operação e manter referência técnica ao usuário

---

## 12. Endpoints ou Serviços Relacionados

Esta história pode ser implementada majoritariamente como suporte transversal, mas alguns endpoints/serviços podem existir.

### Serviços esperados
- serviço de auditoria de eventos
- serviço de registro de consentimento
- serviço de anonimização lógica
- serviço de recuperação de histórico de aceite, quando necessário

### Endpoints possíveis
### GET `/audit/logs`
- consulta logs administrativos, se exposto nesta etapa

### GET `/terms/acceptance-history`
- histórico de aceite

### POST `/privacy/anonymize-user`
- anonimização lógica de usuário, se implementado já nesta fase

---

## 13. Critérios de Aceite

- O sistema deve registrar eventos mínimos de login.
- O sistema deve registrar eventos mínimos de aceite de termos.
- O sistema deve registrar ações administrativas críticas.
- Os logs devem conter ator, ação, entidade, resultado e data/hora.
- O sistema não deve expor senha em logs.
- O sistema deve mascarar ou proteger campos sensíveis em logs.
- O histórico de consentimento deve ser imutável.
- Os logs de auditoria devem ser append-only.
- Dados reais devem permanecer restritos ao ambiente de produção.
- O sistema deve preparar a base para anonimização e revogação futura.
- O sistema deve manter separação entre dados públicos e dados sensíveis.

---

## 14. Fora do Escopo Desta Etapa

- painel completo de compliance
- fluxo completo de solicitação do titular
- portabilidade automatizada
- revogação via interface final do usuário
- anonimização em massa com workflow completo
- dashboard jurídico/administrativo avançado

---

## 15. Observações Técnicas Finais

Esta história deve ser tratada como uma funcionalidade transversal de infraestrutura e governança, não apenas como uma tela.

Seu papel é garantir que a aplicação já nasça com:

- separação correta de dados
- trilha mínima de auditoria
- preservação de consentimento
- base de compliance coerente com a LGPD

Ela prepara a plataforma para a Sprint 3, onde os temas de privacidade, retenção, exclusão e transparência poderão ser aprofundados.

---

## 16. Riscos Técnicos Conhecidos

- ausência de append-only real pode comprometer auditoria
- proteção insuficiente de campos sensíveis pode ferir compliance
- inconsistência entre consentimento e versão de política pode gerar risco jurídico
- falta de separação clara entre ambientes pode expor dados reais fora de produção

---

## 17. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Documentação de LGPD Compliance | Documentação | Regras de proteção, consentimento, auditoria e separação de ambientes | _inserir link do documento quando existir_ | Base validada |
| Estrutura de logs sensíveis | Arquitetura | Modelo inicial de trilha de auditoria | N/A | Em definição |
| Estrutura de consentimento | Arquitetura | Modelo de versionamento e aceite de políticas | N/A | Em definição |