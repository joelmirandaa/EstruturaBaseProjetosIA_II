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
- Runtime da linguagem (ex.: Node.js `>= 20`): versão fixada em `.nvmrc` / `.tool-versions`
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
├── .claude/            # configuração do Claude Code (sem coautor nos commits)
├── .github/            # SECURITY, CODEOWNERS, templates de PR e issue
├── agents/             # agentes de IA: formatação, redação, design, performance, segurança
├── docs/
│   ├── padroes/        # CONTRIBUTING (branches e commits) e STYLEGUIDE
│   ├── requisitos/     # requisitos funcionais, não funcionais e regras de negócio
│   ├── assets/         # logo, favicon, ícones, imagens, fontes, mockups
│   ├── ...             # ADRs, arquitetura, API, dados, design, qualidade, operação
│   └── CHANGELOG.md
├── src/                # código-fonte
├── tests/              # testes
├── AGENTS.md           # regras e inicialização dos agentes de IA
├── CLAUDE.md
├── LICENSE
└── README.md
```

## Documentação

O índice de toda a documentação está em [docs/README.md](docs/README.md).

## Contribuindo

Leia o [CONTRIBUTING.md](docs/padroes/CONTRIBUTING.md) antes de abrir uma branch ou PR. Padrão de código em [STYLEGUIDE.md](docs/padroes/STYLEGUIDE.md).

## Licença

Distribuído sob a licença descrita em [LICENSE](LICENSE).
