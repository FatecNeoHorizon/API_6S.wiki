## 1. User Story
As an administrator, I want to create and manage terms of use and privacy policies, so that users always accept the active versions required by the platform and the system maintains auditable consent records.

---

## 2. Requirements Relacionados
- RF07 — User and Profile Management
- RF10 — LGPD Compliance

---

## 3. Objetivo Funcional

Permitir o gerenciamento de termos de uso e políticas de privacidade da plataforma, incluindo criação, edição, versionamento, publicação, inativação e registro de aceite dos usuários.

Esta história cobre:

- listagem de termos
- criação de rascunhos
- edição de termos
- publicação de novas versões
- controle de status
- histórico recente de aceite
- integração com o fluxo de primeiro acesso

A funcionalidade deve garantir que o sistema sempre apresente ao usuário as **versões ativas mais recentes** dos documentos obrigatórios e preserve um histórico auditável de consentimento, em conformidade com a LGPD.

---

## 4. Interpretação Consolidada

Esta história representa a base documental e operacional da camada de consentimento da plataforma.

Ela não trata apenas do CRUD de documentos legais. Ela também estrutura o mecanismo pelo qual o sistema:

- versiona políticas
- define quais documentos estão ativos
- controla obrigatoriedade
- registra aceite de forma auditável
- mantém rastreabilidade histórica

Com a documentação de LGPD já definida, a funcionalidade deve respeitar o princípio de transparência e manter o texto completo das versões publicadas, além de preservar o histórico de consentimento como registro imutável.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- listagem de termos
- filtro por status
- busca por tipo ou descrição
- criação de termo em draft
- edição de termo draft ou ativo
- publicação de termo
- inativação automática da versão anterior ativa
- exclusão apenas de drafts
- histórico recente de aceite
- integração com primeiro acesso para documentos obrigatórios

Esta versão **não contempla**:

- workflow jurídico complexo
- assinatura eletrônica avançada
- aprovação multi-etapa
- revogação de consentimento via interface do usuário final
- gestão de múltiplos documentos legais fora dos tipos previstos

---

## 6. Tipos de Documento da Primeira Versão

Tipos suportados:

- `Terms of Use`
- `Privacy Policy (LGPD)`

### Observação
A funcionalidade deve permitir expansão futura para outros tipos de documento, mas nesta etapa o foco é nos dois documentos obrigatórios do primeiro acesso.

---

## 7. Regras de Negócio

- Apenas administradores podem acessar `/terms-management`.
- O sistema deve permitir criar termos em status `Draft`.
- O sistema deve permitir publicar termos em status `Active`.
- Ao publicar uma nova versão de um termo do mesmo tipo, a versão ativa anterior deve ser automaticamente inativada.
- O sistema deve permitir editar termos em status:
  - `Draft`
  - `Active`
- Apenas termos em status `Draft` podem ser excluídos.
- Termos `Active` e `Inactive` não podem ser apagados.
- O fluxo de primeiro acesso deve exibir sempre a versão ativa mais recente dos documentos obrigatórios.
- O aceite dos documentos deve ser registrado com:
  - usuário
  - tipo do documento
  - versão
  - data/hora
- O histórico de aceite não deve ser sobrescrito ou removido.

---

## 8. Regras de LGPD Aplicáveis

- O sistema deve garantir transparência sobre os documentos legais apresentados ao usuário.
- O texto completo da versão da política deve ser preservado.
- O versionamento deve permitir identificar exatamente qual conteúdo foi aceito.
- O consentimento deve ser explícito.
- O consentimento deve ser registrável e auditável.
- O histórico de consentimento deve ser imutável.
- Caso exista revogação futura, ela deve ser registrada como novo evento, e não como alteração do aceite anterior.
- A funcionalidade deve preparar suporte a modelagem por cláusula, quando adotada.
- O sistema deve preservar o conteúdo integral das versões publicadas para fins de prova e auditoria.

---

## 9. Estrutura Funcional

## 9.1 Listagem de Termos
**Route:** `/terms-management`  
**Access:** Administrator only

### Componentes
- card `Active Terms`
- card `Drafts`
- card `Inactive`
- card `Users Who Accepted`
- abas/filtros por status
- campo de busca
- tabela de termos
- painel de histórico recente de aceite
- botão `+ New Term`

### Colunas da tabela
- tipo
- versão
- status
- obrigatório
- data de publicação
- descrição
- ações

---

## 9.2 Criar Termo

### Campos
- tipo
- versão
- descrição
- obrigatório / opcional
- conteúdo completo do documento

### Ações
- cancelar
- salvar draft
- publicar termo

---

## 9.3 Editar Termo

### Regra
Disponível apenas para:
- `Draft`
- `Active`

### Campos
- mesmos campos da criação, preenchidos com os dados existentes

---

## 9.4 Excluir Draft

### Regra
Apenas documentos em status `Draft` podem ser excluídos.

### Comportamento esperado
- exibir confirmação
- remover permanentemente o draft
- não permitir exclusão de `Active` ou `Inactive`

---

## 10. Definição Técnica

### 10.1 Armazenamento
- `PostgreSQL` para:
  - versões de política
  - cláusulas, quando aplicável
  - histórico de consentimento
- `MongoDB` não participa desta funcionalidade

### 10.2 Estruturas previstas
A modelagem deve suportar:

- `TB_POLICY_VERSION`
- `TB_POLICY_CLAUSE`, quando aplicável
- `TB_CONSENT_LOG`

### 10.3 Versionamento
Cada versão publicada deve armazenar:

- tipo da política
- número da versão
- descrição
- conteúdo integral
- status
- data de publicação

### 10.4 Consentimento
O aceite deve ser registrado como evento imutável.

Campos mínimos esperados:
- usuário
- policy_version_id
- tipo de ação
- data/hora
- origem, quando aplicável

### 10.5 Modelagem por cláusula
Se a equipe implementar granularidade por cláusula, cada cláusula deve ter:

- identificador
- texto
- indicador `MANDATORY`

Nesta sprint, isso pode ficar estruturado como base, mesmo que a UI ainda opere por documento completo.

---

## 11. Endpoints Sugeridos

### GET `/terms`
- lista termos

### POST `/terms`
- cria termo

### PUT `/terms/{id}`
- edita termo

### POST `/terms/{id}/publish`
- publica termo

### DELETE `/terms/{id}`
- exclui draft

### GET `/terms/acceptance-history`
- consulta histórico recente de aceite

---

## 12. Logs e Auditoria Inicial

O sistema deve registrar, no mínimo:

- criação de termo
- edição de termo
- publicação de termo
- exclusão de draft
- aceite de termo pelo usuário

### Regras de log
- registrar ator
- registrar ação
- registrar entidade
- registrar resultado
- registrar data/hora
- não expor indevidamente conteúdo sensível em logs auxiliares
- preservar trilha de consentimento de forma append-only

---

## 13. Critérios de Aceite

- O sistema deve permitir criar termo em status draft.
- O sistema deve permitir editar termo draft ou ativo.
- O sistema deve permitir publicar termo.
- O sistema deve inativar automaticamente a versão ativa anterior do mesmo tipo ao publicar nova versão.
- O sistema deve listar termos por status.
- O sistema deve permitir busca por tipo ou descrição.
- Apenas drafts devem poder ser excluídos.
- O sistema deve armazenar o texto completo da versão publicada.
- O sistema deve exibir os termos ativos no fluxo de primeiro acesso.
- O sistema deve registrar aceite vinculado ao usuário e à versão aceita.
- O histórico de aceite deve ser preservado de forma imutável.

---

## 14. Fora do Escopo Desta Etapa

- aprovação jurídica multi-etapa
- assinatura digital avançada
- portal de revogação pelo usuário final
- painel completo de compliance
- cláusulas opcionais com lógica avançada de jornada
- automação jurídica de revisão documental

---

## 15. Observações Técnicas Finais

Esta história é a base documental da conformidade com LGPD no sistema.

Ela deve garantir que:

- os documentos legais sejam versionados corretamente
- o conteúdo aceito pelo usuário possa ser recuperado e auditado
- o sistema tenha fonte confiável para o fluxo de primeiro acesso
- o histórico de consentimento não seja perdido nem adulterado

A modelagem correta desta história é essencial para evitar retrabalho nas funcionalidades de LGPD da Sprint 3.

---

## 16. Riscos Técnicos Conhecidos

- falta de versionamento correto pode inviabilizar prova de consentimento
- edição inadequada de termo ativo pode comprometer rastreabilidade
- ausência de imutabilidade no consentimento pode enfraquecer auditoria
- mudança futura para modelagem por cláusula pode exigir migração estrutural

---

## 17. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Tela de Gestão de Termos | UI | Listagem e administração de termos | _inserir link do artefato quando existir_ | Em definição |
| Modal de Criação de Termo | UI | Cadastro de nova versão de termo | _inserir link do artefato quando existir_ | Em definição |
| Modal de Edição de Termo | UI | Atualização de termo draft ou ativo | _inserir link do artefato quando existir_ | Em definição |
| Histórico de Aceite | Funcionalidade | Registro auditável de consentimento | N/A | Em definição |