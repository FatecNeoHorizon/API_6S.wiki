## 1. User Story
As an administrator, I want to create, edit, list and manage users, so that I can control who has access to the platform and maintain user records in compliance with LGPD principles.

---

## 2. Requirements Relacionados
- RF07 — User and Profile Management
- RF10 — LGPD Compliance

---

## 3. Objetivo Funcional

Permitir ao administrador gerenciar os usuários da plataforma por meio de listagem, criação, edição, ativação, inativação e remoção lógica, mantendo os dados mínimos necessários para acesso ao sistema.

Esta história cobre:

- listagem de usuários
- criação de usuário
- edição de usuário
- alteração de status
- remoção lógica / anonimização, conforme regra adotada
- visualização resumida de perfis
- busca por nome ou email

A funcionalidade deve respeitar os princípios da LGPD, garantindo minimização de dados, proteção de informações pessoais, integridade referencial e rastreabilidade administrativa.

---

## 4. Interpretação Consolidada

Esta história representa a camada administrativa de cadastro e manutenção de usuários da plataforma.

Embora o gerenciamento de usuários tenha sido tratado como entrega opcional em parte do alinhamento inicial, o escopo atual da Sprint 2 indica uma entrega parcial e estruturada dessa funcionalidade, incluindo:

- CRUD de usuários
- backend de cadastro
- integração com primeiro acesso
- base inicial de conformidade com LGPD

A funcionalidade não deve ser tratada apenas como cadastro comum. Ela também precisa atender regras de proteção de dados pessoais, retenção lógica e manutenção de vínculo técnico com logs e consentimentos.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- listagem de usuários
- busca por nome e email
- criação de usuário
- edição de usuário
- alteração de perfil
- alteração de status
- integração com fluxo de primeiro acesso
- armazenamento em PostgreSQL
- proteção de dados pessoais conforme diretrizes LGPD
- remoção lógica com preservação de integridade referencial

Esta versão **não contempla**:

- autenticação avançada por permissão granular
- RBAC completo
- workflow de aprovação de cadastro
- exclusão física definitiva em cascata
- portal de autosserviço completo para direitos do titular
- gestão completa de revogação LGPD pelo usuário final

---

## 6. Perfis da Primeira Versão

Perfis previstos:

- `Administrator`
- `Analyst`
- `Viewer`

### Interpretação operacional inicial
- `Administrator`: acesso às telas administrativas de usuários, termos e recursos de gestão
- `Analyst`: acesso às telas analíticas da plataforma
- `Viewer`: acesso somente leitura, quando habilitado

### Observação
Nesta etapa, os perfis existem como classificação de acesso e organização do cadastro.  
O detalhamento fino das permissões pode ser aprofundado posteriormente.

---

## 7. Regras de Negócio

- Apenas usuários com perfil `Administrator` podem acessar `/user-management`.
- O cadastro mínimo do usuário deve conter:
  - nome completo
  - email
  - perfil
- O usuário criado não recebe senha no ato do cadastro.
- A senha será definida pelo próprio usuário no fluxo de primeiro acesso.
- O email deve ser único no sistema.
- O administrador pode:
  - criar usuários
  - editar usuários
  - alterar perfil
  - alterar status
  - remover logicamente usuários
- O status do usuário deve permitir, no mínimo:
  - `Active`
  - `Inactive`
- A remoção de usuário deve preservar a integridade com:
  - logs
  - consentimentos
  - histórico de ações
- A exclusão física não deve ser o comportamento padrão desta versão.
- O comportamento preferencial deve ser:
  - `soft delete`
  - anonimização de dados pessoais
  - preservação do identificador técnico do usuário

---

## 8. Regras de LGPD Aplicáveis

- A funcionalidade deve seguir os princípios de:
  - finalidade
  - adequação
  - necessidade
  - segurança
  - prevenção
  - responsabilização
- O sistema deve armazenar apenas os dados pessoais estritamente necessários:
  - nome
  - email
  - senha
  - perfil
- O email deve seguir a estratégia de proteção definida pela arquitetura:
  - valor protegido/criptografado
  - hash para consulta/lookup, quando aplicável
- A remoção do usuário deve preservar:
  - integridade referencial
  - rastreabilidade de auditoria
- Em caso de exclusão/anonymização:
  - dados pessoais devem ser sobrescritos com valores anonimizados
  - `DELETED_AT` deve ser preenchido
  - `ACTIVE` deve ser definido como falso
  - o UUID técnico do usuário deve ser preservado
- O sistema deve evitar exposição indevida de dados pessoais em telas administrativas e logs.
- O sistema deve permitir futura implementação dos direitos do titular previstos no Art. 18 da LGPD.

---

## 9. Estrutura Funcional

## 9.1 Listagem de Usuários
**Route:** `/user-management`  
**Access:** Administrator only

### Componentes
- card `Total Users`
- card `Active Users`
- card `Inactive Users`
- barra de busca
- tabela de usuários
- botão `+ New User`

### Colunas da tabela
- avatar + nome
- email
- perfil
- status
- último acesso
- ações

---

## 9.2 Criar Usuário

### Campos
- nome completo
- email
- perfil

### Regras
- email deve ser único
- usuário criado segue para fluxo de primeiro acesso
- nenhum valor de senha é definido no cadastro administrativo

---

## 9.3 Editar Usuário

### Campos
- nome completo
- email
- perfil
- status

### Regras
- alterações devem ser persistidas em PostgreSQL
- alterações administrativas devem ser registradas em log, quando essa trilha estiver disponível

---

## 9.4 Remover Usuário

### Regra da versão inicial
A remoção deve seguir política de exclusão lógica e anonimização, preservando vínculo técnico com auditoria.

### Comportamento esperado
- dados pessoais deixam de ser exibidos
- usuário deixa de ser ativo
- registros de consentimento e logs permanecem íntegros
- a operação deve ser irreversível do ponto de vista funcional, caso essa seja a decisão da equipe

---

## 10. Definição Técnica

### 10.1 Armazenamento
- `PostgreSQL` para:
  - usuários
  - perfis
  - status
  - credenciais
  - consentimentos
  - logs sensíveis
- `MongoDB` não participa desta funcionalidade

### 10.2 Proteção dos campos sensíveis
- senha armazenada como hash seguro
- email protegido conforme arquitetura
- nenhum dado sensível deve ser salvo em texto puro fora da política definida

### 10.3 Remoção lógica
O modelo deve prever, no mínimo:
- `ACTIVE`
- `DELETED_AT`

E, quando aplicável:
- rotina de anonimização de nome e email

---

## 11. Endpoints Sugeridos

### GET `/users`
- lista usuários

### POST `/users`
- cria usuário

### PUT `/users/{id}`
- atualiza usuário

### PATCH `/users/{id}/status`
- altera status do usuário

### DELETE `/users/{id}`
- executa remoção lógica/anônima conforme regra da aplicação

---

## 12. Logs e Auditoria Inicial

A funcionalidade deve registrar, no mínimo:

- criação de usuário
- edição de usuário
- alteração de status
- remoção lógica/anônima

### Regras de log
- registrar ator da ação
- registrar data/hora
- registrar entidade afetada
- registrar resultado da operação
- não expor senha em logs
- evitar exposição integral de email em logs, conforme política de mascaramento

---

## 13. Critérios de Aceite

- O sistema deve listar usuários cadastrados.
- O sistema deve permitir busca por nome e email.
- O sistema deve permitir criar novo usuário.
- O sistema deve permitir editar usuário existente.
- O sistema deve permitir alterar perfil e status.
- O sistema deve armazenar os dados em PostgreSQL.
- O email deve ser único.
- O usuário criado deve seguir para fluxo de primeiro acesso.
- O sistema deve armazenar apenas os dados mínimos necessários.
- O sistema deve permitir remoção lógica do usuário.
- O sistema deve anonimizar os dados pessoais quando a política de remoção for aplicada.
- O sistema deve preservar integridade referencial com logs e consentimentos.
- O sistema não deve expor dados sensíveis em logs em claro.

---

## 14. Fora do Escopo Desta Etapa

- RBAC completo
- permissões finas por recurso
- autosserviço completo do usuário
- exportação de dados do titular
- workflow completo de requisição de exclusão
- painel avançado de auditoria e compliance

---

## 15. Observações Técnicas Finais

Esta história representa a base administrativa de gestão de usuários da plataforma e deve ser implementada com foco em:

- simplicidade operacional
- integração com primeiro acesso
- proteção de dados pessoais
- preparação para conformidade com LGPD

A principal decisão arquitetural desta etapa é evitar exclusão física como regra padrão, priorizando remoção lógica e anonimização para manter consistência com auditoria, consentimento e integridade referencial.

---

## 16. Riscos Técnicos Conhecidos

- indefinição sobre exclusão física versus remoção lógica pode gerar retrabalho
- ausência de matriz detalhada de permissões pode limitar clareza de perfis
- proteção inadequada do email pode ferir a estratégia de LGPD
- inconsistência entre status do usuário e fluxo de primeiro acesso pode causar bloqueios operacionais

---

## 17. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Tela de Gestão de Usuários | UI | Listagem administrativa de usuários | _inserir link do artefato quando existir_ | Em definição |
| Modal de Criação de Usuário | UI | Cadastro inicial de usuário | _inserir link do artefato quando existir_ | Em definição |
| Modal de Edição de Usuário | UI | Alteração de dados cadastrais e perfil | _inserir link do artefato quando existir_ | Em definição |
| Modal de Remoção de Usuário | UI | Confirmação de remoção lógica/anônima | _inserir link do artefato quando existir_ | Em definição |
