# Nome do Projeto

> Uma frase dizendo o que o projeto faz e para quem.

![status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow) ![versão](https://img.shields.io/badge/vers%C3%A3o-0.1.0-blue)

## Sumário

- [Sobre](#sobre)
- [Stack](#stack)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Rodando localmente](#rodando-localmente)
- [Testes](#testes)
- [Deploy](#deploy)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Documentação](#documentação)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## Sobre

Explicação breve (3 a 5 linhas): qual problema o projeto resolve, quem usa e qual o resultado esperado.

**Principais funcionalidades**

- Funcionalidade 1
- Funcionalidade 2
- Funcionalidade 3

## Stack

| Camada         | Tecnologia            |
| -------------- | --------------------- |
| Linguagem      | ex.: TypeScript 5     |
| Framework      | ex.: Node.js / NestJS |
| Banco de dados | ex.: PostgreSQL 16    |
| Testes         | ex.: Vitest           |
| Infra          | ex.: Docker           |

## Pré-requisitos

- Git
- Runtime da linguagem (ex.: Node.js `>= 20`) — versão fixada em `.nvmrc` / `.tool-versions`
- Docker e Docker Compose (para banco e serviços locais)

## Instalação

```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
cp .env.example .env   # preencha os valores locais
<comando de instalação>  # ex.: npm ci
```

## Rodando localmente

```bash
docker compose up -d     # sobe banco e dependências
<comando de migração>    # ex.: npm run db:migrate
<comando de dev>         # ex.: npm run dev
```

A aplicação fica disponível em `http://localhost:3000`.

## Testes

```bash
<comando de teste>           # todos os testes
<comando de teste:unit>      # unitários
<comando de teste:e2e>       # ponta a ponta
<comando de cobertura>       # relatório de cobertura
<comando de lint>            # lint + formatação
```

A estratégia completa está em [docs/qualidade/estrategia-de-testes.md](docs/qualidade/estrategia-de-testes.md).

## Deploy

Resumo do fluxo (detalhes em [docs/qualidade/ci-cd.md](docs/qualidade/ci-cd.md)):

1. PR aprovado e mergeado em `develop` → deploy automático em **staging**.
2. Release mergeada em `main` com tag `vX.Y.Z` → deploy em **produção**.

## Estrutura de pastas

```
.
├── .github/            # templates de PR/issue, CODEOWNERS, workflows
├── agents/             # instruções dos agentes de IA (segurança, performance, design, formatação)
├── docs/               # documentação técnica (requisitos, ADRs, arquitetura, operação, assets)
├── src/                # código-fonte
├── tests/              # testes
├── AGENTS.md           # regras gerais para agentes de IA
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── STYLEGUIDE.md
```

## Documentação

O índice de toda a documentação está em [docs/README.md](docs/README.md).

## Contribuindo

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir uma branch ou PR. Padrão de código em [STYLEGUIDE.md](STYLEGUIDE.md).

## Licença

Distribuído sob a licença descrita em [LICENSE](LICENSE).
