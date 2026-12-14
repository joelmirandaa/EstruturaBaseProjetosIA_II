# Nome do Projeto

> Uma frase dizendo o que o projeto faz e para quem.

## Sobre

Explicação breve (3 a 5 linhas): qual problema o projeto resolve, quem usa e qual o resultado esperado.

**Principais funcionalidades**

- Funcionalidade 1
- Funcionalidade 2

## Stack

| Camada         | Tecnologia            |
| -------------- | --------------------- |
| Linguagem      | ex.: TypeScript 5     |
| Framework      | ex.: Node.js          |
| Banco de dados | ex.: PostgreSQL 16    |
| Testes         | ex.: Vitest           |

## Pré-requisitos

- Git
- Runtime da linguagem (ex.: Node.js `>= 20`)
- Docker (opcional, para banco e serviços locais)

## Instalação

```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
cp .env.example .env   # preencha os valores locais
<comando de instalação>  # ex.: npm ci
```

## Rodando localmente

```bash
<comando de migração>    # ex.: npm run db:migrate
<comando de dev>         # ex.: npm run dev
```

A aplicação fica disponível em `http://localhost:3000`.

## Testes

```bash
<comando de teste>       # todos os testes
<comando de lint>        # lint + formatação
```

## Deploy

```bash
<comando de deploy>      # ex.: push na main → deploy automático
```

## Estrutura de pastas

```
.
├── agents/        # instruções dos agentes de IA
├── docs/          # requisitos, decisões, arquitetura, design, assets
├── src/           # código-fonte
├── tests/         # testes
├── AGENTS.md      # regras gerais para agentes de IA
├── CHANGELOG.md
├── CONTRIBUTING.md  # fluxo de trabalho e padrão de commits
└── STYLEGUIDE.md
```

Índice da documentação: [docs/README.md](docs/README.md).
