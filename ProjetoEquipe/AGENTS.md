# AGENTS.md — Instruções para Agentes de IA

Este arquivo é lido por agentes de IA (Claude Code, Codex, Cursor, Copilot etc.) antes de trabalhar no projeto. Ele vale para **todas** as tarefas; os agentes especializados em [agents/](agents/) complementam estas regras.

## 1. Antes de começar qualquer tarefa

1. Leia o [README.md](README.md) para entender o projeto, a stack e os comandos.
2. Leia os requisitos e regras ligados à tarefa:
   - [Requisitos funcionais](docs/requisitos/requisitos-funcionais.md) (RF-xxx)
   - [Requisitos não funcionais](docs/requisitos/requisitos-nao-funcionais.md) (RNF-xxx)
   - [Regras de negócio](docs/requisitos/regras-de-negocio.md) (RN-xxx)
3. Consulte os [ADRs](docs/adr/) antes de propor mudança de arquitetura ou tecnologia.
4. Analise a arquitetura e os arquivos existentes; reutilize o que já existe.

## 2. Comandos do projeto

```bash
<instalar>     # ex.: npm ci
<dev>          # ex.: npm run dev
<lint>         # ex.: npm run lint
<testes>       # ex.: npm test
<build>        # ex.: npm run build
```

Rode lint e testes antes de considerar uma tarefa concluída.

## 3. Regras obrigatórias

- Siga o [STYLEGUIDE.md](STYLEGUIDE.md) e as regras de formatação em [agents/formatacao.md](agents/formatacao.md).
- Siga o fluxo de branches e o padrão de commits do [CONTRIBUTING.md](CONTRIBUTING.md): `tipo: descrição curta`.
- **Não faça commit nem push sem autorização explícita.** Analise o `git diff` antes de qualquer commit.
- Não descarte alterações existentes do desenvolvedor.
- Não introduza dependências, frameworks ou mudanças estruturais desnecessárias.
- Não remova funcionalidades nem altere regras de negócio sem pedido explícito.
- Validações e permissões sempre no backend.
- Nunca coloque segredos no código; use variáveis de ambiente e atualize o [.env.example](.env.example) quando criar uma nova.
- Nunca exiba credenciais, tokens ou dados pessoais em respostas, logs ou commits.
- Não invente requisitos: se algo não estiver definido, pergunte ou registre a suposição.
- Toda regra de negócio nova ou alterada precisa de teste.

## 4. Agentes especializados

| Agente | Arquivo | Quando usar |
| --- | --- | --- |
| Formatação | [agents/formatacao.md](agents/formatacao.md) | Sempre ao criar, editar ou formatar código |
| Design | [agents/design.md](agents/design.md) | Criar ou alterar interfaces |
| Performance | [agents/otimizacao-performance.md](agents/otimizacao-performance.md) | Auditoria e otimização de velocidade |
| Segurança | [agents/auditoria-seguranca.md](agents/auditoria-seguranca.md) | Auditoria de segurança e correções |

## 5. Ao terminar uma tarefa

- Informe os arquivos alterados e o motivo.
- Informe os testes executados e o resultado (inclusive falhas).
- Liste o que ficou pendente ou não pôde ser verificado.
- Atualize a documentação afetada (requisitos, ADR, CHANGELOG, `.env.example`, OpenAPI).
