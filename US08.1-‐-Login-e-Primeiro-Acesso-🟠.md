## 1. User Story
As a registered user, I want to log into the platform and complete my first access flow, so that I can securely activate my account and access the system.

---

## 2. Requirements Relacionados
- RF07 — User and Profile Management
- RF10 — LGPD Compliance
- RNF02 — Application Startup and Stability

---

## 3. Objetivo Funcional

Permitir que usuários previamente cadastrados acessem a plataforma por meio de autenticação e concluam o fluxo de primeiro acesso, definindo senha e aceitando os termos obrigatórios antes de entrar no sistema.

Esta história cobre:

- tela de login
- backend de login
- fluxo de primeiro acesso
- definição de senha
- aceite obrigatório dos termos ativos
- registro de consentimento
- redirecionamento ao dashboard após conclusão

---

## 4. Interpretação Consolidada

Esta funcionalidade representa a porta de entrada da camada sensível da aplicação, sendo responsável por autenticação, ativação inicial da conta e registro de consentimento do usuário.

Além de permitir acesso ao sistema, o fluxo de primeiro acesso inicia a base de conformidade com LGPD, pois:

- coleta apenas os dados mínimos necessários
- exige aceite explícito dos documentos obrigatórios
- registra consentimento com rastreabilidade
- protege credenciais e dados pessoais em PostgreSQL

A funcionalidade deve operar exclusivamente sobre a camada de dados sensíveis, separada da base pública da ANEEL/BDGD.

---

## 5. Escopo da Primeira Versão

Esta versão contempla:

- login com email e senha
- validação de credenciais em PostgreSQL
- fluxo de primeiro acesso para usuários pendentes
- definição de senha com regras mínimas
- aceite obrigatório dos termos ativos
- registro de data/hora do aceite
- redirecionamento ao dashboard após conclusão

Esta versão **não contempla**:

- MFA
- SSO
- recuperação completa de senha
- política avançada de sessão
- gestão avançada de revogação de consentimento pelo usuário final

---

## 6. Regras de Negócio

- O login deve validar credenciais exclusivamente em PostgreSQL.
- Se o usuário estiver em primeiro acesso, deve ser redirecionado para `/first-access`.
- O usuário só poderá acessar o sistema após:
  - definir senha válida
  - aceitar os termos obrigatórios ativos
- A senha deve ser armazenada apenas como hash seguro.
- O algoritmo de hash deve seguir a política definida pela arquitetura, preferencialmente `Argon2id`.
- A senha nunca pode ser armazenada em texto puro.
- O aceite dos termos deve ser registrado com:
  - usuário
  - versão do termo/política
  - data/hora
  - tipo de documento
- O consentimento deve ser armazenado como evento imutável.
- O histórico de consentimento não deve ser sobrescrito nem apagado.
- Se houver modelagem por cláusula, o aceite deve respeitar a granularidade prevista.
- O usuário deve ser redirecionado ao dashboard após completar o onboarding.

---

## 7. Regras de LGPD Aplicáveis

- O sistema deve seguir os princípios de:
  - finalidade
  - adequação
  - necessidade
  - transparência
  - segurança
  - responsabilização
- Apenas os dados mínimos necessários devem ser usados para autenticação:
  - nome
  - email
  - senha
  - perfil
- Dados pessoais e credenciais devem permanecer exclusivamente em PostgreSQL.
- O consentimento deve ser explícito para os documentos obrigatórios.
- O histórico de consentimento deve ser preservado para prova futura.
- Nenhum dado sensível deve ser exposto em logs em texto claro.
- O email deve seguir a estratégia de proteção definida pela arquitetura:
  - valor protegido/criptografado para uso operacional
  - hash para lookup, quando aplicável

---

## 8. Estrutura Funcional

## 8.1 Login
**Route:** `/login`  
**Access:** Public

### Componentes
- logo e nome da plataforma
- campo de email
- campo de senha
- checkbox "remember me"
- link "forgot password?"
- botão "sign in"
- rodapé institucional

### Comportamento esperado
- validar credenciais
- redirecionar para dashboard quando o usuário já estiver regular
- redirecionar para primeiro acesso quando o cadastro estiver pendente

---

## 8.2 Primeiro Acesso — Etapa 1
**Route:** `/first-access`

### Objetivo
Definir senha inicial do usuário.

### Componentes
- stepper de progresso
- campo de nova senha
- checklist de requisitos
- campo de confirmação de senha
- botão "continue"

### Regras
- senha deve ter:
  - mínimo de 8 caracteres
  - letra minúscula
  - letra maiúscula
  - número
  - caractere especial
- botão "continue" só é habilitado quando:
  - todos os critérios forem atendidos
  - confirmação da senha coincidir

---

## 8.3 Primeiro Acesso — Etapa 2

### Objetivo
Aceitar os termos obrigatórios.

### Componentes
- stepper
- accordion de termos de uso
- checkbox de aceite
- accordion de política de privacidade
- checkbox de aceite
- botão "back"
- botão "complete registration"

### Regras
- exibir a versão ativa mais recente de:
  - termos de uso
  - política de privacidade
- o botão final só pode ser habilitado quando ambos forem aceitos
- registrar aceite com data/hora
- concluir onboarding e liberar acesso ao dashboard

---

## 9. Definição Técnica

### 9.1 Armazenamento
- `PostgreSQL` para:
  - usuários
  - credenciais
  - consentimento
  - logs sensíveis
- `MongoDB` não participa desta funcionalidade

### 9.2 Proteção de credenciais
- senha armazenada como `PASSWORD_HASH`
- nunca armazenar senha em claro
- proteção do email conforme arquitetura:
  - valor protegido/criptografado
  - hash para busca, quando aplicável

### 9.3 Consentimento
O registro de consentimento deve preservar:

- usuário
- documento
- versão
- data/hora
- resultado do evento

Se houver revogação futura, ela deve gerar novo evento, sem alteração do aceite anterior.

---

## 10. Endpoints Sugeridos

### POST `/auth/login`
- autentica o usuário
- retorna sessão/token conforme implementação

### POST `/auth/first-access/password`
- define a senha inicial

### POST `/auth/first-access/accept-terms`
- registra aceite dos termos obrigatórios

---

## 11. Logs e Auditoria Inicial

O sistema deve registrar, no mínimo:

- tentativa de login relevante
- login concluído com sucesso
- definição inicial de senha
- aceite de termos

### Regras de log
- logs devem conter data/hora
- logs devem conter identificador do ator
- logs não devem expor senha
- campos sensíveis devem ser mascarados ou protegidos
- registros de consentimento devem ser append-only

---

## 12. Critérios de Aceite

- O sistema deve permitir login com email e senha.
- O sistema deve identificar usuários em primeiro acesso.
- O sistema deve exigir definição de senha válida no primeiro acesso.
- O sistema deve exigir aceite dos termos obrigatórios ativos.
- O sistema deve registrar o aceite com data/hora e vínculo ao usuário.
- O sistema deve impedir acesso ao dashboard sem concluir o fluxo.
- A senha deve ser armazenada com hash seguro em PostgreSQL.
- O sistema não deve armazenar senha em texto puro.
- O sistema deve manter histórico imutável de consentimento.
- O sistema deve registrar eventos mínimos de login e onboarding.
- O sistema não deve expor dados sensíveis em logs em claro.

---

## 13. Fora do Escopo Desta Etapa

- MFA
- SSO
- recuperação avançada de senha
- revogação manual de consentimento pelo usuário
- painel completo de auditoria
- gestão avançada de sessão

---

## 14. Observações Técnicas Finais

Esta história representa a base de autenticação e onboarding seguro da plataforma, além de iniciar a conformidade com LGPD no fluxo de entrada do usuário.

Ela deve ser implementada com separação clara entre:

- autenticação
- proteção de credenciais
- aceite de termos
- rastreabilidade de consentimento

A funcionalidade prepara a base para etapas posteriores de gestão de usuários, termos e direitos do titular.

---

## 15. Riscos Técnicos Conhecidos

- inconsistência entre versões ativas de termos pode afetar o fluxo de aceite
- falhas no versionamento de consentimento podem comprometer auditoria
- exposição indevida de email ou IP em logs pode ferir a estratégia de proteção
- se a modelagem por cláusula for adotada depois, pode exigir ajuste no registro inicial de consentimento

---

## 16. Referência de Artefatos

| Artefato | Tipo | Descrição | Link | Status |
|---|---|---|---|---|
| Tela de Login | UI | Tela inicial de autenticação | _inserir link do artefato quando existir_ | Em definição |
| Tela de Primeiro Acesso — Etapa 1 | UI | Definição inicial de senha | _inserir link do artefato quando existir_ | Em definição |
| Tela de Primeiro Acesso — Etapa 2 | UI | Aceite de termos obrigatórios | _inserir link do artefato quando existir_ | Em definição |