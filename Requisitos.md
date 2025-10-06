# 📋 Sistema de Gestão de Não Conformidades (MVP)

Este documento descreve os **critérios de aceite** do MVP do sistema de **Gestão de Não Conformidades (RNC)**.  
O objetivo é garantir que todas as funcionalidades essenciais estejam contempladas, testadas e entregues de acordo com os requisitos de negócio.

---

## 🎯 Objetivo Geral

Substituir as planilhas atuais de controle de não conformidades por um sistema online simples, acessível e seguro, permitindo:
- Registro rápido de RNC pelos colaboradores.
- Acompanhamento e gestão centralizada pela consultora/admin.
- Histórico completo de alterações e planos de ação.
- Relatórios básicos de acompanhamento e exportação.

---

## 👥 Perfis de Usuário

| Perfil | Permissões Principais |
|--------|------------------------|
| **Colaborador** | Registrar novas RNC, listar e acompanhar suas RNCs, anexar evidências e comentários. |
| **Consultora/Admin** | Visualizar e editar todas as RNCs, definir responsáveis e prazos, cadastrar planos de ação, verificar eficácia e encerrar registros. |

---

## 🧩 Fluxo de Status da RNC

1. **Aberta** → criada pelo colaborador.  
2. **Em Análise** → triagem inicial da consultora.  
3. **Ações em Andamento** → plano de ação executando.  
4. **Aguardando Verificação** → aguardando checagem de eficácia.  
5. **Encerrada** → após verificação positiva.

Cada transição deve gerar um **registro no histórico**, contendo data, responsável e ação executada.

---

## ✅ Critérios de Aceite

### 1. Registro de RNC (Colaborador)
- [ ] O colaborador consegue registrar uma RNC informando:
  - Setor/Processo
  - Tipo de não conformidade
  - Descrição
  - Anexos (opcional)
- [ ] O sistema gera automaticamente número e data da RNC.
- [ ] Após salvar, a RNC aparece na listagem do colaborador e no painel da consultora.
- [ ] O usuário recebe confirmação de envio bem-sucedido.

---

### 2. Listagem e Detalhamento (Colaborador)
- [ ] A listagem exibe número, data, tipo, status e responsável.
- [ ] Filtros disponíveis: período e status.
- [ ] É possível abrir uma RNC para visualizar detalhes e anexos.
- [ ] O colaborador pode adicionar comentários e novas evidências.
- [ ] Recebe notificação quando sua RNC for encerrada.

---

### 3. Painel de Gestão (Consultora/Admin)
- [ ] Exibe todas as RNCs com filtros por:
  - Período
  - Setor
  - Tipo
  - Status
  - Responsável
- [ ] A consultora pode editar tipo, gravidade, responsável e prazo.
- [ ] Pode alterar status conforme o fluxo definido.
- [ ] O sistema mantém trilha de auditoria: quem alterou, o que alterou e quando.

---

### 4. Plano de Ação
- [ ] É possível adicionar um ou mais itens ao plano de ação:
  - Descrição
  - Responsável
  - Prazo
  - Status
- [ ] Cada item pode ser atualizado individualmente.
- [ ] O sistema registra o histórico de alterações do plano.

---

### 5. Atendimentos e Histórico
- [ ] A consultora pode registrar atendimentos ou observações.
- [ ] Comentários e anexos são vinculados à RNC.
- [ ] O histórico mostra data, autor e conteúdo de cada interação.

---

### 6. Verificação de Eficácia e Encerramento
- [ ] É obrigatório registrar o resultado da verificação antes de encerrar.
- [ ] Status só pode ser marcado como “Encerrada” após eficácia positiva.
- [ ] O sistema registra quem realizou a verificação e quando.
- [ ] O colaborador recebe notificação de encerramento.

---

### 7. Cadastros Básicos (Admin)
- [ ] É possível gerenciar:
  - Setores/Processos
  - Tipos de Não Conformidade
  - Responsáveis
  - (Causas – opcional no MVP)
- [ ] Os cadastros alimentam os formulários de registro e filtros.

---

### 8. Relatórios e Exportação
- [ ] Painel com contagem e distribuição de RNCs por:
  - Status
  - Setor
  - Tipo
  - Responsável
- [ ] Os resultados podem ser exportados em formato CSV.
- [ ] Indicadores básicos (totais e percentuais) visíveis no painel.

---

### 9. Notificações
- [ ] Quando uma RNC é atribuída a um responsável, ele é notificado.
- [ ] Quando uma RNC é encerrada, o colaborador é notificado.
- [ ] Notificações podem ocorrer via e-mail (ou outro canal configurável).

---

## ⚙️ Regras de Negócio

- Cada usuário pertence a um **CNPJ (empresa/cliente)** e **setor**.
- Colaboradores só visualizam suas próprias RNCs.
- Campos obrigatórios no registro inicial: setor, tipo e descrição.
- Somente a consultora pode:
  - Alterar responsável, gravidade e prazos.
  - Mudar status.
  - Encerrar a RNC.

---

## 📊 Relatórios e Indicadores (MVP)
- Total de RNCs abertas, em andamento e encerradas.
- Distribuição por setor, tipo e responsável.
- Exportação CSV para auditorias externas.

---

## 🔒 Requisitos Não Funcionais
- Interface intuitiva e mobile-first.
- Histórico completo de alterações (auditoria).
- Suporte a múltiplos clientes (CNPJ).
- Acesso web com autenticação segura.
- Dados exportáveis para auditoria.

---

## 🚫 Fora de Escopo (MVP)
- Dashboards avançados com KPIs complexos.
- Integrações com IA para sugestão de tipo.
- Automação de plano de ação além das notificações mínimas.

---

## 🧾 Versão
**MVP v1.0**  
_Última atualização: outubro/2025_

---