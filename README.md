# 💳 PayMonitor Ops — Sistema de Monitoramento de SLA & Escalonamento de Incidentes de Pagamento

![Fintech Core](https://img.shields.io/badge/Domain-Fintech%20%2F%20Payments-06b6d4?style=for-the-badge)
![Python Engine](https://img.shields.io/badge/Engine-Python%203.x-38bdf8?style=for-the-badge)
![Power Automate](https://img.shields.io/badge/Orchestration-Power%20Automate-047857?style=for-the-badge)

O **PayMonitor Ops** é uma solução automatizada desenvolvida para monitorar o SLA de sincronização entre bases de dados operacionais e o portal central de um ecossistema de meios de pagamento (Fintech).

A solução utiliza uma arquitetura híbrida onde um motor em **Python** avalia as regras lógicas de desfasamento temporal e o **Microsoft Power Automate** executa as ações operacionais (notificações no Teams, e-mails de escalonamento e inserções no banco de registros de incidentes).

---

## 🏢 Dicionário de Componentes do Domínio

Para manter a conformidade de confidencialidade e segurança, todos os sistemas e portais utilizam a seguinte nomenclatura de mercado:

| Componente | Tipo | Função no Ecossistema |
| :--- | :--- | :--- |
| **`PayMonitor Core`** | Portal Central | Painel consolidado que exibe o status de atualização das bases de dados. |
| **`PIX_SETTLEMENT_CORE`** | Serviço Crítico | Sistema legado de liquidação e conciliação de transações Pix. |
| **`CARD_CLEARING_HUB`** | Serviço Legado | Barramento de processamento e liquidação de arranjos de cartão. |
| **`OPEN_FINANCE_GATEWAY`** | Gateway | Interface de integração com o ecossistema Open Finance. |
| **`ACCOUNT_LEDGER_DB`** | Base Core | Livro-razão e cadastro unificado de contas digitais. |
| **`CREDIT_RISK_ENGINE`** | Motor Analítico | Motor de análise de risco, crédito e prevenção a fraudes. |
| **`ITSM_FINTECH_OPS`** | Tabela de Registro | Banco de dados centralizador dos chamados e históricos de incidentes. |

---

## 📊 Portal PayMonitor Ops
![alt text](images/PayMonitor_Core.png)

---

## ⚙️ Regras de Negócio e Escalonamento

### 1. Validação Primária: SLA do Portal Central (`PayMonitor Core`)

Antes de avaliar serviços individuais, o sistema monitora a saúde e atualização do próprio portal central:

* **Métrica Avaliada:** Diferença entre a hora atual ($T_{atual}$) e a coluna `Atualização PayMonitor` ($T_{PayMonitor}$).
* **Regra de Atraso:** Se $T_{atual} - T_{PayMonitor} > 3\text{ horas}$, o portal é considerado **desatualizado**.
* **Ação Executada:** Abertura automática de chamado via API para notificar a equipe de Infraestrutura/NOC indicando quais bases estão desfasadas.
* **Precedência de Execução:** A verificação dos serviços de pagamento individuais (ex: `PIX_SETTLEMENT_CORE`) **somente é acionada se a coluna do `PayMonitor Core` estiver atualizada**.

---

### 2. Validação Secundária: Régua do Serviço Crítico (`PIX_SETTLEMENT_CORE`)

Quando a base central está normalizada, o Python calcula o gap de atualização do módulo Pix:

* **Gatilho de Incidente:** A coluna `Atualização Legado` do Pix está atrasada em **2 horas ou mais** em relação à coluna `Atualização PayMonitor` ($T_{PayMonitor} - T_{Legado} \ge 2h$).

Ao identificar essa inconsistência, é acionada a **Régua de Escalonamento Automático**:

#### 🟡 Nível 1 — Abertura e Notificação Operacional
* Disparo de mensagem imediata no canal do **Microsoft Teams** do time responsável.
* Persistência do incidente na tabela de registros (`ITSM_FINTECH_OPS`).

#### 🟠 Nível 2 — Escalonamento para Coordenação (1h sem solução)
* Se em **1 hora** após o Nível 1 o incidente permanecer aberto:
  * Envio de **Cartão Adaptativo** no Teams solicitando abertura de ticket.
  * Atualização do status do registro no banco de incidentes.
  * Disparo de e-mail de alerta com alta prioridade acionando o **Coordenador de Plantão**.

#### 🔴 Nível 3 — Escalonamento Executivo (12h pós Nível 2)
* Se em **12 horas** após o Nível 2 o problema persistir sem solução:
  * Disparo de e-mail de emergência para a **Gerência Executiva / Diretoria de TI**.
  * Alerta crítico no Teams com flag de alta prioridade.

---

## 🔄 Fluxo do Sistema

```text
[Python Engine]
   │
   ├── 1. Valida PayMonitor Core (> 2h desatualizado?)
   │      ├── SIM ──► Dispara chamado de infraestrutura e encerra execução.
   │      └── NÃO ──► Prossegue para validação dos serviços legados.
   │
   └── 2. Valida PIX_SETTLEMENT_CORE (≥ 4h de atraso relativo?)
          │
          └── SIM ──► Envia Webhook JSON para o Power Automate
                        │
                        ├── Case Nível 1: Mensagem Teams N1 + Inserção Banco ITSM
                        ├── Case Nível 2: Cartão Adaptativo + E-mail Coordenador
                        └── Case Nível 3: E-mail Gerência Executiva + Alerta Máximo
```

## 🔄 Fluxo do Power Automate
![Imagem automação](images/Fluxo_Power_Automate.png)