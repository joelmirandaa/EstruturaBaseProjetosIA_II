# Requisitos Funcionais (RF)

Descrevem **o que** o sistema deve fazer. Cada requisito tem um ID estável — nunca reutilize um ID removido.

**Prioridade (MoSCoW):** Must (obrigatório) · Should (importante) · Could (desejável) · Won't (fora do escopo agora)
**Status:** Proposto · Aprovado · Em desenvolvimento · Concluído · Descartado

## Resumo

| ID | Nome | Módulo | Prioridade | Status |
| --- | --- | --- | --- | --- |
| RF-001 | Cadastro de usuário | Usuários | Must | Proposto |
| RF-002 | | | | |

---

## RF-001 — Cadastro de usuário

- **Descrição:** O sistema deve permitir que um visitante crie uma conta informando nome, e-mail e senha.
- **Ator(es):** Visitante
- **Prioridade:** Must
- **Regras de negócio relacionadas:** RN-001
- **Requisitos não funcionais relacionados:** RNF-003 (segurança)
- **Pré-condições:** O e-mail não pode estar cadastrado.
- **Fluxo principal:**
  1. O visitante acessa a página de cadastro.
  2. Preenche os dados e envia.
  3. O sistema valida, cria a conta e envia e-mail de confirmação.
- **Fluxos alternativos / exceções:**
  - E-mail já cadastrado → mensagem informando, sem revelar dados da conta existente.
- **Critérios de aceite:**
  - [ ] Dado um e-mail novo, quando envio o formulário válido, então a conta é criada.
  - [ ] Dado um e-mail existente, quando envio, então vejo a mensagem de erro.

---

<!-- Copie o bloco abaixo para cada novo requisito

## RF-000 — Nome

- **Descrição:** O sistema deve ...
- **Ator(es):**
- **Prioridade:**
- **Regras de negócio relacionadas:**
- **Requisitos não funcionais relacionados:**
- **Pré-condições:**
- **Fluxo principal:**
  1.
- **Fluxos alternativos / exceções:**
- **Critérios de aceite:**
  - [ ] Dado ..., quando ..., então ...
-->
