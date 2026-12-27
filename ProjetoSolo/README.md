<!-- README do projeto final. Preenchido pelo agente nas fases 1, 2, 3 e 8 do AGENTS.md. -->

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
├── .claude/            # configuração dos agentes de IA (CLAUDE.md, regras, subagentes, comandos)
├── .github/            # fluxo de trabalho e padrão de commits
├── docs/               # requisitos, ADRs, arquitetura, dados, API, design, assets, plano, qualidade
├── src/                # código-fonte
├── tests/              # testes de integração e E2E
├── AGENTS.md           # instruções e fluxo de criação para agentes de IA
├── CHANGELOG.md
├── LICENSE
└── README.md
```

Índice da documentação: [docs/README.md](docs/README.md).
