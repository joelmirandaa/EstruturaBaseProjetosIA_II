# Guia de Migração

Como atualizar entre versões com **breaking changes**. Cada versão MAJOR ganha uma seção.

## De 1.x para 2.0

**Resumo:** o que mudou e por quê.

| Antes (1.x) | Depois (2.0) | Ação necessária |
| --- | --- | --- |
| `GET /v1/users` | `GET /v2/usuarios` | Atualizar a URL no cliente |

**Passo a passo**

1. Atualize as variáveis de ambiente (novas: `...`; removidas: `...`).
2. Rode as migrations: `<comando>`.
3. ...

**Período de compatibilidade:** a versão antiga permanece disponível até AAAA-MM-DD.
