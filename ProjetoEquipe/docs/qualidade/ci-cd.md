# Pipeline de CI/CD

```mermaid
flowchart LR
  A[Push / PR] --> B[Instalar deps]
  B --> C[Lint + formatação]
  C --> D[Testes unitários]
  D --> E[Testes de integração]
  E --> F[Auditoria de dependências]
  F --> G[Build]
  G -->|merge em develop| H[Deploy staging]
  H --> I[Testes E2E / smoke]
  G -->|tag vX.Y.Z em main| J[Deploy produção]
  J --> K[Smoke test + monitoramento]
```

| Etapa | Gatilho | Comando | Falha bloqueia? |
| --- | --- | --- | --- |
| Lint | todo push/PR | `<lint>` | Sim |
| Testes unitários | todo push/PR | `<test:unit>` | Sim |
| Testes de integração | PR | `<test:integration>` | Sim |
| Auditoria de dependências | PR | `<audit>` | Sim (alto/crítico) |
| Build | PR | `<build>` | Sim |
| Deploy staging | merge em `develop` | automático | — |
| E2E | após deploy em staging | `<test:e2e>` | Bloqueia release |
| Deploy produção | tag `vX.Y.Z` em `main` | automático/manual com aprovação | — |

## Segredos do pipeline

Configurados no provedor de CI (ex.: GitHub Actions Secrets). Nunca no YAML.

## Rollback

1. Reverter para a tag anterior (`redeploy vX.Y.Z-1`).
2. Se houve migration, seguir o plano de rollback descrito no PR.
3. Abrir postmortem se houve impacto ao usuário.
