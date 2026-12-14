# Modelo de Dados

## Diagrama ER

```mermaid
erDiagram
  USUARIOS ||--o{ PEDIDOS : faz
  USUARIOS {
    uuid id PK
    string nome
    string email UK
    string senha_hash
    timestamp criado_em
  }
  PEDIDOS {
    uuid id PK
    uuid usuario_id FK
    decimal total
    string status
    timestamp criado_em
  }
```

## Tabelas

### `usuarios`

| Coluna | Tipo | Nulo | Padrão | Descrição |
| --- | --- | --- | --- | --- |
| id | uuid | não | gerado | Chave primária |
| email | varchar(255) | não | | Único (RN-001) |

**Índices:** `usuarios_email_uk (email)`

## Migrations

- Ficam em `[caminho das migrations]`, versionadas e nomeadas `AAAAMMDDHHMMSS_descricao`.
- Nunca edite uma migration já aplicada em outro ambiente: crie uma nova.
- Toda migration precisa de rollback (down) ou justificativa de por que não tem.
- Mudanças destrutivas (drop de coluna) são feitas em duas releases: deixar de usar → remover.

## Convenções

- Tabelas no plural, `snake_case`. Colunas `snake_case`.
- Toda tabela tem `id`, `criado_em`, `atualizado_em`.
- Exclusão lógica (`excluido_em`) quando houver exigência de histórico.
- Dados pessoais identificados para atender à LGPD.
