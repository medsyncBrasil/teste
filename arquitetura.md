# MedSync — Documento de Arquitectura para Revisão e Evolução

**Preparado por:** Daniel Pozzatti  
**Data:** Março 2026

---

## 1. Contexto e Visão do Produto

O MedSync é uma plataforma brasileira de gestão de autorizações médicas, focada em solicitações cirurgicas no setor privado nacional. O objectivo é simplificar o fluxo de solicitação e autorização de cirurgias entre médicos, hospitais e operadoras de saúde, reduzindo o trabalho administrativo e acelerando o atendimento ao paciente.

A plataforma está actualmente em produção com utilizadores reais e precisa de evoluir para suportar um modelo multi-organização (B2B), mantendo compatibilidade com os dados existentes.

---

## 2. Estado Actual — O que está Implementado

### 2.1 Modelo de Dados Central

O sistema actual tem o **utilizador (médico) como entidade central**. Todos os recursos pertencem directamente ao utilizador.

**Entidades principais:**

| Entidade | Descrição |
|---|---|
| `users` | Médico registado com CRM, especialidade e UF |
| `patients` | Pacientes cadastrados e associados a um ou mais médicos |
| `medical_orders` | Pedidos de autorização Cirurgicas |
| `hospitals` | Hospitais onde o médico actua |
| `surgical_procedures` | Biblioteca de procedimentos cirúrgicos |
| `surgical_approaches` | Condutas cirúrgicas com OPME, fornecedores e justificativas |
| `anatomical_regions` | Regiões anatómicas para categorização |
| `cid_codes` | Classificação Internacional de Doenças |
| `procedures` | Tabela CBHPM de procedimentos |
| `opme_items` | Itens de OPME (órteses, próteses, materiais) |
| `suppliers` | Fornecedores de OPME |
| `surgery_appointments` | Calendário cirúrgico |
| `subscription_plans` | Planos de subscrição (Trial, Mensal, Anual) |

**Estrutura de um pedido médico (`medical_orders`):**
- Pertence a um `user` (médico)
- Associado a um `patient`, `hospital`, `anatomical_region`
- Contém CIDs, procedimentos CBHPM, itens OPME, fornecedores, condutas cirúrgicas
- Tem um fluxo de status (rascunho → enviado → aprovado/negado)
- Gera PDF com justificativa clínica

### 2.2 Funcionalidades Implementadas

- **Autenticação e registo** com validação de CRM junto ao CFM
- **Gestão de pedidos** com fluxo de autorização completo
- **Geração de PDF** dos pedidos
- **Calendário cirúrgico** com drag-and-drop
- **OCR de carteiras de plano** via Google Cloud Vision
- **Biblioteca de procedimentos cirúrgicos** com condutas e OPME pré-configurados
- **Integração com Stripe** para subscrições (trial, mensal, anual, vitalício)
- **Geração de justificativas clínicas** por IA (via N8N/webhook)
- **Sistema de permissões** por papel (`roles` e `user_permissions`)
- **Multi-especialidade** com filtro por especialidade médica
- **Notificações** internas no sistema

### 2.3 Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + TypeScript + Vite + TailwindCSS + Shadcn/ui |
| Backend | Node.js + Express + TypeScript |
| Base de dados | PostgreSQL 17 (Neon) + Drizzle ORM |
| Pagamentos | Stripe |
| OCR | Google Cloud Vision API |
| Automações | N8N (webhooks) |
| Hosting | Coolify (homologação e produção) + Replit (desenvolvimento) |

### 2.4 Schema Actual

O schema completo pode ser exportado da base de dados de produção com o comando:

```bash
https://dbdiagram.io/d/69b88da678c6c4bc7afa99d7
```

---

## 3. Evolução Necessária — Modelo Multi-Organização

### 3.1 O Problema Actual

O sistema actual não permite:
- Múltiplos médicos partilharem pacientes e pedidos numa mesma entidade
- Uma secretária aceder ao sistema em nome de um médico
- Um médico convidar um anestesista ou auxiliar para um pedido cirúrgico específico
- Gerir uma clínica ou hospital como entidade independente

### 3.2 Novo Modelo Conceptual

O **sistema deve migrar de utilizador-cêntrico para organização-cêntrica.**

```
Organização
    ├── Membros (com papéis)
    │     ├── Médico (admin da organização)
    │     ├── Médico (membro)
    │     ├── Anestesista
    │     ├── Auxiliar cirúrgico
    │     └── Secretária
    ├── Pacientes (partilhados dentro da organização)
    ├── Pedidos médicos
    └── Calendário cirúrgico (Cada médico ve o seu calendario a organização vê calendário global)
```

### 3.3 Tipos de Organização

| Tipo | Descrição |
|---|---|
| Consultório individual | Um único médico — equivale ao modelo actual |
| Clínica | Múltiplos médicos, secretárias, partilha de pacientes |
| Equipa cirúrgica | Médico + anestesista + auxiliares, focada em cirurgias |
| Hospital | Entidade maior, potencialmente multi-clínica |

### 3.4 Papéis e Permissões por Organização

| Papel | O que pode fazer |
|---|---|
| **Admin** | Gerir membros, configurar organização, ver todos os pedidos |
| **Médico** | Criar e gerir os seus pedidos, ver pacientes da organização |
| **Secretária** | Criar e editar pedidos em nome de um ou mais médicos, gerir agenda |
| **Anestesista** | Ver pedidos cirúrgicos em que é convidado |
| **Auxiliar** | Ver pedidos cirúrgicos em que participa |

### 3.5 Casos de Uso Prioritários

**CU-01: Médico cria organização**
- O médico que se regista pode criar uma organização (consultório, clínica, equipa)
- Torna-se automaticamente admin
- Utilizadores existentes devem ser migrados para uma organização individual automaticamente

**CU-02: Médico convida membros**
- Admin envia convite por email com papel definido
- Convidado recebe email, aceita e fica ligado à organização
- Um utilizador pode pertencer a mais do que uma organização

**CU-03: Secretária gere em nome do médico**
- Secretária loga com a sua própria conta
- Selecciona o médico em nome de quem actua
- Cria e edita pedidos — o pedido fica assinado pelo médico, não pela secretária
- Médico recebe notificação para rever e aprovar antes de enviar

**CU-04: Equipa cirúrgica num pedido**
- Após criar um pedido cirúrgico, o médico pode convidar ou seleccionar a equipa (anestesista, auxiliar)
- Cada membro convidado recebe notificação e pode confirmar participação, os elementos convidados conseguem visualizar o pedido, verificar estado do pedido e data da cirurgia quando agendada.
- Após cirurgia realizada, deverá ser possivel confirmar os elementos que participaram da cirurgia com o documento final do ato cirurgico. 

**CU-05: Partilha de pacientes**
- Pacientes pertencem à organização, não ao médico individual
- Qualquer médico da organização pode ver e criar pedidos para o mesmo paciente
- Histórico de pedidos por paciente é visível para toda a equipa

### 3.6 Entidades Novas Propostas

| Tabela | Descrição |
|---|---|
| `organizations` | Entidade principal — consultório, clínica, equipa, hospital |
| `organization_members` | Associação utilizador ↔ organização com papel e estado |
| `invitations` | Convites pendentes (email + papel + token) |


---

## 5. Restrições e Requisitos de Migração

- O sistema tem **dados reais em produção** — a migração não pode apagar dados existentes
- Cada utilizador actual deve ser automaticamente associado a uma organização (pelo menos individual)
- A API actual deve manter compatibilidade durante a transição (não quebrar o frontend de uma vez)
- O modelo de subscrições Stripe precisará de revisão para suportar billing por organização


*Documento preparado com base no estado actual do codebase e base de dados de produção — Março 2026*
