# AGENTS.md — Instruções para Agentes de IA

Este arquivo é lido por agentes de IA (Claude Code, Codex, Cursor, Copilot etc.) antes de trabalhar no projeto. Projeto solo: o dono do projeto é o único revisor.

## 1. Antes de começar qualquer tarefa

1. Leia o [README.md](README.md) para entender o projeto, a stack e os comandos.
2. Leia os requisitos e regras ligados à tarefa em [docs/requisitos/](docs/requisitos/):
   requisitos funcionais (RF), não funcionais (RNF) e regras de negócio (RN).
3. Consulte os [ADRs](docs/adr/) antes de propor mudança de arquitetura ou tecnologia.
4. Analise os arquivos existentes e reutilize o que já existe.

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

- Siga o [STYLEGUIDE.md](STYLEGUIDE.md) e [agents/formatacao.md](agents/formatacao.md).
- Siga o padrão de commits do [CONTRIBUTING.md](CONTRIBUTING.md): `tipo: descrição curta`.
- **Não faça commit nem push sem autorização explícita.** Analise o `git diff` antes de qualquer commit.
- Não descarte alterações existentes.
- Não introduza dependências ou mudanças estruturais desnecessárias.
- Não remova funcionalidades nem altere regras de negócio sem pedido explícito.
- Validações e permissões sempre no backend.
- Nunca coloque segredos no código; use variáveis de ambiente e atualize o [.env.example](.env.example).
- Não invente requisitos: se algo não estiver definido, pergunte.

## 4. Agentes especializados

| Agente | Arquivo | Quando usar |
| --- | --- | --- |
| Formatação | [agents/formatacao.md](agents/formatacao.md) | Sempre ao criar, editar ou formatar código |
| Design | [agents/design.md](agents/design.md) | Criar ou alterar interfaces |
| Performance | [agents/otimizacao-performance.md](agents/otimizacao-performance.md) | Auditoria e otimização de velocidade |
| Segurança | [agents/auditoria-seguranca.md](agents/auditoria-seguranca.md) | Auditoria de segurança antes de publicar |

## 5. Ao terminar uma tarefa

- Informe os arquivos alterados, os testes executados e o resultado.
- Liste o que ficou pendente ou não pôde ser verificado.
- Atualize a documentação afetada (requisitos, ADR, CHANGELOG, `.env.example`).
