# Estrutura Base de Projetos IA

Modelo de repositório para iniciar projetos de software desenvolvidos com agentes de IA, como Claude Code, Codex, Cursor e Copilot. Ele entrega a estrutura de pastas, a documentação e as instruções que conduzem o agente desde a coleta de requisitos até a entrega de um site, sistema web, aplicativo mobile ou API

## Para que serve

Um agente de IA trabalha melhor quando encontra o projeto organizado e com instruções claras. Este modelo resolve o início do projeto:

- **Documentação pronta para preencher.** Requisitos, regras de negócio, stack, arquitetura, banco de dados, API e design já têm um template. O agente apenas edita os arquivos, sem inventar formato.
- **Fluxo de criação definido.** O `AGENTS.md` de cada modelo descreve oito fases, da visão do produto à entrega. O agente faz as perguntas, registra as respostas nos arquivos certos e só passa à fase seguinte com autorização.
- **Padrões de mercado.** Estrutura de pastas, Conventional Commits, SemVer, ADRs, OpenAPI, diagramas C4 e arquivos reconhecidos pelo GitHub (`.github/CONTRIBUTING.md`, `SECURITY.md`, `CODEOWNERS`).
- **Controle do usuário.** Antes de cada ação no código, o agente informa o que vai fazer e o que não vai fazer, e aguarda autorização. Commits e push só acontecem com permissão.

## Qual modelo usar

| Modelo | Quando usar | Diferenças |
| --- | --- | --- |
| [ProjetoSolo](ProjetoSolo/) | Uma pessoa desenvolve o projeto | Branch `main` com branches curtas, sem revisão obrigatória e checklist antes do push |
| [ProjetoEquipe](ProjetoEquipe/) | Duas ou mais pessoas desenvolvem o projeto | Git Flow, pull requests com revisão, CODEOWNERS, templates de PR e issue, política de segurança, RFCs, CI/CD, monitoramento, runbooks e postmortems |

Os dois modelos compartilham o mesmo fluxo de criação, os mesmos templates de documentação e os mesmos agentes.

## Como funciona

Ao abrir o projeto, o agente lê a estrutura e todos os arquivos `.md`, verifica o que falta preencher e informa em que fase o projeto está. A partir daí, conduz as fases em ordem:

| Fase | Etapa | O que o agente registra |
| --- | --- | --- |
| 1 | Visão e requisitos | Objetivo, público, tipo de entrega, requisitos funcionais, regras de negócio e requisitos não funcionais |
| 2 | Stack | Linguagem, frameworks, banco, hospedagem e forma de empacotamento, com justificativa (ADR) |
| 3 | Ambiente e pré-requisitos | Versões, `.gitignore`, Docker, banco local, variáveis de ambiente, comandos e licença |
| 4 | Arquitetura, dados e API | Diagramas, modelo de dados e contrato da API |
| 5 | Design | Guia visual e logo; o agente gera o favicon e os ícones a partir da logo |
| 6 | Plano de implementação | Etapas de desenvolvimento, aprovadas pelo usuário |
| 7 | Desenvolvimento | Código em `src/`, uma etapa por vez, com testes e registro de cada etapa |
| 8 | Entrega | Auditorias de segurança e performance, build final, README e CHANGELOG atualizados |

O usuário pode responder às perguntas do agente ou preencher os arquivos manualmente. Quando não souber responder uma questão técnica, o agente propõe a opção mais adequada e pede confirmação.

## Como usar

1. Copie o modelo escolhido para uma pasta nova:

   ```bash
   npx degit joelmirandaa/EstruturaBaseProjetosIA_II/ProjetoSolo meu-projeto
   ```

   Para o modelo de equipe, troque `ProjetoSolo` por `ProjetoEquipe`. Sem Node.js, clone o repositório e copie a pasta:

   ```bash
   git clone https://github.com/joelmirandaa/EstruturaBaseProjetosIA_II.git
   cp -r EstruturaBaseProjetosIA_II/ProjetoSolo meu-projeto
   ```

2. Inicie o Git no novo projeto:

   ```bash
   cd meu-projeto
   git init -b main
   ```

3. Abra o projeto no agente de IA. No Claude Code, digite `/iniciar`. Em outras ferramentas, peça: "Leia o AGENTS.md e inicie o projeto".
4. Responda às perguntas de cada fase e autorize as etapas propostas.

## Estrutura de cada modelo

```
meu-projeto/
├── .claude/              # configuração dos agentes
│   ├── CLAUDE.md         # carrega o AGENTS.md e as regras no Claude Code
│   ├── agents/           # subagentes: design, performance, segurança
│   ├── regras/           # regras sempre ativas: formatação e redação
│   ├── commands/         # comando /iniciar
│   └── settings.json     # desativa a coautoria da IA nos commits
├── .github/              # contribuição e padrão de commits (equipe: também PR, issue, CODEOWNERS, SECURITY)
├── docs/                 # requisitos, ADRs, arquitetura, dados, API, design, assets, plano, qualidade, auditorias
├── src/                  # código-fonte
├── tests/                # testes de integração e E2E
├── AGENTS.md             # instruções e fluxo de criação para qualquer agente de IA
├── CHANGELOG.md
├── LICENSE
├── README.md             # README do projeto final, preenchido pelo agente
├── .editorconfig
├── .env.example
└── .gitignore
```

## Compatibilidade

| Ferramenta | Suporte |
| --- | --- |
| Claude Code | Completo: `AGENTS.md` e regras carregados por `.claude/CLAUDE.md`, subagentes, comando `/iniciar` e configuração sem coautoria |
| Codex, Cursor, Copilot e outros | Leem o `AGENTS.md` na raiz, que indica os arquivos de regras e agentes em `.claude/` |

## Regras seguidas pelos agentes

- Commits no padrão `tipo: descrição curta`, sem coautor ou assinatura da IA.
- Nenhum commit ou push sem autorização.
- Documentação em linguagem formal e objetiva, sem emojis e sem travessões.
- Código formatado conforme a convenção de cada linguagem.
- Validações e permissões no backend; segredos apenas em variáveis de ambiente.
- Toda mudança no projeto atualiza a documentação correspondente.
