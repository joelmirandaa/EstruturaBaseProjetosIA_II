# Guia de Contribuição

Este documento define **como** o código entra no repositório: branches, commits, pull requests e revisão.

## 1. Fluxo de branches (Git Flow)

| Branch          | Origem    | Destino            | Uso                                     |
| --------------- | --------- | ------------------ | --------------------------------------- |
| `main`          | -         | -                  | Código em produção. Protegida.          |
| `develop`       | `main`    | -                  | Integração da próxima versão. Protegida.|
| `feature/*`     | `develop` | `develop`          | Nova funcionalidade.                    |
| `fix/*`         | `develop` | `develop`          | Correção de bug fora de produção.       |
| `release/*`     | `develop` | `main` + `develop` | Preparação de versão (só ajustes finais).|
| `hotfix/*`      | `main`    | `main` + `develop` | Correção urgente em produção.           |

**Nomenclatura:** `tipo/ID-descricao-curta` em kebab-case.

```
feature/123-cadastro-de-usuario
fix/145-calculo-de-frete
hotfix/1.4.3-erro-no-login
release/1.5.0
```

**Regras**

- Nunca faça commit direto em `main` ou `develop`.
- Mantenha a branch atualizada com `git rebase develop` (evite merge commits em branches pessoais).
- Branches de vida curta: idealmente até 3 dias.

> Times que fazem deploy contínuo podem adotar **trunk-based** (só `main` + branches curtas + feature flags). Registre a escolha em um ADR.

## 2. Padrão de commits

Siga rigorosamente o padrão de commits semânticos:

```
tipo: descrição curta do que foi feito
```

| Tipo        | Quando usar                          |
| ----------- | ------------------------------------ |
| `feat:`     | Nova funcionalidade                  |
| `fix:`      | Correção de bugs                     |
| `chore:`    | Manutenção e dependências            |
| `refactor:` | Melhoria interna do código           |
| `style:`    | Ajustes visuais e formatação         |
| `docs:`     | Documentação                         |
| `test:`     | Testes                               |
| `perf:`     | Otimização de desempenho             |
| `ci:`       | Integração contínua e deploy         |

**Regras obrigatórias**

- Utilize letras minúsculas.
- Use verbos no presente.
- Escreva mensagens curtas e objetivas.
- Não misture tarefas diferentes no mesmo commit.
- Analise o `git diff` antes de realizar commits.
- Não inclua arquivos não relacionados ou informações sensíveis.
- Não descarte alterações existentes.
- Não faça push sem autorização.
- Não adicione coautores nem assinaturas de IA (`Co-Authored-By:`, "Generated with Claude Code" e similares), salvo pedido explícito. O autor é sempre o usuário configurado no Git.

**Exemplos**

```
feat: adiciona cadastro de usuarios
fix: corrige erro no login
perf: otimiza consultas do banco
refactor: simplifica servico de pagamentos
```

**Relação com a versão (SemVer):** `feat` → MINOR · `fix`/`perf` → PATCH · mudança incompatível → MAJOR (descreva no corpo do commit com `BREAKING CHANGE:`).

Mantenha o histórico do Git organizado, com commits específicos e seguindo sempre esse padrão.

## 3. Pull Requests

1. Abra o PR contra `develop` (ou `main` para hotfix).
2. Título no padrão de commit: `tipo: descrição`.
3. Preencha o [template de PR](../../.github/pull_request_template.md) por completo.
4. PR pequeno: idealmente até **400 linhas** alteradas. Maior que isso, divida.
5. CI precisa estar verde (lint, testes, build).
6. Mínimo de **1 aprovação** (2 para áreas críticas: ver [CODEOWNERS](../../.github/CODEOWNERS)).
7. Merge via **squash** em `develop`; **merge commit** de `release/*` e `hotfix/*` em `main`.
8. Apague a branch depois do merge.

## 4. Checklist de revisão (para quem revisa)

- [ ] O código faz o que o PR diz e atende aos requisitos/regras de negócio citados.
- [ ] Segue o [STYLEGUIDE.md](STYLEGUIDE.md).
- [ ] Tem testes cobrindo o caminho feliz e os casos de erro.
- [ ] Não há segredos, credenciais ou dados pessoais no código ou nos logs.
- [ ] Entradas externas são validadas; consultas são parametrizadas.
- [ ] Não introduz consultas N+1, loops caros ou chamadas bloqueantes desnecessárias.
- [ ] Mudanças de API/banco têm migração e estão documentadas.
- [ ] CHANGELOG atualizado (quando aplicável).

Comentários de revisão: use prefixos: `bloqueante:`, `sugestão:`, `dúvida:`, `nit:`.

## 5. Versionamento e releases

- [SemVer](https://semver.org/lang/pt-BR/): `MAJOR.MINOR.PATCH`.
- Toda release atualiza o [CHANGELOG.md](../CHANGELOG.md) e gera uma tag `vX.Y.Z`.

## 6. Contribuição de agentes de IA

Agentes seguem as mesmas regras deste guia, mais as do [AGENTS.md](../../AGENTS.md). Todo PR feito com ajuda de agente passa por revisão humana.
