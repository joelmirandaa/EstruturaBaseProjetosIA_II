# Regras de Negócio (RN)

Políticas, restrições e cálculos que vêm **do negócio**, não da tecnologia. Valem independentemente de como o sistema é implementado.

> Regra de ouro: toda regra de negócio é validada **no backend**. O frontend pode repetir a validação apenas para melhorar a experiência.

## Resumo

| ID | Nome | Módulo | Origem | Status |
| --- | --- | --- | --- | --- |
| RN-001 | E-mail único por usuário | Usuários | [área/pessoa] | Ativa |
| RN-002 | | | | |

---

## RN-001 — E-mail único por usuário

- **Descrição:** Cada e-mail só pode estar associado a uma conta.
- **Origem:** [quem definiu a regra]
- **Aplica-se a:** RF-001
- **Condição:** Ao criar ou alterar uma conta.
- **Ação / resultado:** Se o e-mail já existir, a operação é recusada.
- **Exceções:** Nenhuma.
- **Exemplo:** `joao@ex.com` existe → novo cadastro com `JOAO@ex.com` é recusado (comparação sem diferenciar maiúsculas).

---

<!-- Copie para cada nova regra

## RN-000 — Nome

- **Descrição:**
- **Origem:**
- **Aplica-se a:** RF-
- **Condição:**
- **Ação / resultado:**
- **Exceções:**
- **Exemplo:**
-->
