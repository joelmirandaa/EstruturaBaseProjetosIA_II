# AGENTS.md: Instruções para Agentes de IA

Arquivo lido por agentes de IA (Claude Code, Codex, Cursor, Copilot e similares) antes de qualquer trabalho no projeto. As regras valem para todas as tarefas. Os arquivos em `agents/` complementam estas regras por especialidade.

Projeto em equipe: toda mudança passa por pull request e revisão, conforme `docs/padroes/CONTRIBUTING.md`.

## 1. Inicialização obrigatória

Na primeira interação de cada sessão, antes de executar qualquer tarefa:

1. Leia este arquivo por completo.
2. Liste a estrutura de pastas do projeto.
3. Leia todos os arquivos `.md` de `README.md`, `docs/`, `agents/`, `.github/` e o arquivo `.env.example`.
4. Verifique o preenchimento de cada arquivo conforme a seção 2.
5. Atualize a tabela da seção 3 com o estado real de cada arquivo.
6. Informe ao usuário, de forma resumida:
   - o que é o projeto, se o README já estiver preenchido;
   - a lista de arquivos pendentes e o que falta em cada um.
7. Se houver pendências, não inicie o desenvolvimento. Ofereça duas opções ao usuário:
   - preencher os arquivos manualmente;
   - responder à entrevista guiada da seção 4, na qual o agente faz as perguntas e preenche os arquivos.

O desenvolvimento só começa com pendências se o usuário autorizar de forma explícita. Nesse caso, registre na seção 3 quais arquivos ficaram pendentes.

## 2. Critério de arquivo pendente

Um arquivo está pendente quando contém pelo menos um dos itens abaixo:

- a marcação `[PREENCHER]` ou outro texto entre colchetes que indique valor a definir;
- marcadores entre `< >`, como `<comando de dev>`;
- campo com rótulo e sem valor, como `- Nome do projeto:`;
- datas no formato `AAAA-MM-DD`;
- valores de exemplo não substituídos, como `Nome do Projeto`, `exemplo.com`, `@org/time-dev` ou `[TITULAR DOS DIREITOS]`;
- tabela apenas com cabeçalho ou com linhas vazias.

Regras complementares:

- Arquivos `0000-template.md` não entram na verificação. Eles são copiados a cada uso.
- Campo que não se aplica ao projeto recebe o texto `Não se aplica`, seguido do motivo. Nenhum campo fica vazio.
- Exemplos dos templates (RF-001, RN-001, tabelas de exemplo) devem ser substituídos por conteúdo real ou removidos.

## 3. Estado da documentação

Tabela mantida pelo agente. Status possíveis: `Pendente`, `Preenchido`, `Não se aplica`.

| Arquivo | O que precisa ser preenchido | Status |
| --- | --- | --- |
| `README.md` | Nome, descrição, funcionalidades, stack e comandos | Pendente |
| `.env.example` | Variáveis reais do projeto | Pendente |
| `LICENSE` | Ano, titular e tipo de licença | Pendente |
| `docs/padroes/STYLEGUIDE.md` | Idioma do código e ferramentas de lint | Pendente |
| `docs/requisitos/requisitos-funcionais.md` | Requisitos funcionais (RF) | Pendente |
| `docs/requisitos/requisitos-nao-funcionais.md` | Metas de desempenho, segurança e disponibilidade (RNF) | Pendente |
| `docs/requisitos/regras-de-negocio.md` | Regras de negócio (RN) | Pendente |
| `docs/dados/modelo-de-dados.md` | Entidades, tabelas e caminho das migrations | Pendente |
| `docs/arquitetura/README.md` | Diagramas de contexto e containers | Pendente |
| `docs/api/openapi.yaml` | Endpoints e esquemas da API | Pendente |
| `docs/design/guia-de-design.md` | Identidade visual, componentes e páginas | Pendente |
| `docs/assets/logo/` | Logo oficial (favicon e ícones são gerados pelo agente) | Pendente |
| `docs/qualidade/estrategia-de-testes.md` | Ferramentas de teste e metas de cobertura | Pendente |
| `docs/CHANGELOG.md` | URL do repositório e versão inicial | Pendente |
| `agents/auditoria-seguranca.md` | Cabeçalho: projeto, stack e gateway de pagamento | Pendente |
| `.github/SECURITY.md` | E-mail de contato e versões suportadas | Pendente |
| `.github/CODEOWNERS` | Usuários e times responsáveis por cada pasta | Pendente |
| `docs/qualidade/ci-cd.md` | Comandos e gatilhos do pipeline | Pendente |
| `docs/operacao/monitoramento.md` | Métricas, alertas e links dos painéis | Pendente |

## 4. Entrevista guiada

Quando o usuário escolher a entrevista:

1. Faça no máximo cinco perguntas por vez, objetivas e numeradas.
2. Siga esta ordem, pois cada etapa depende da anterior:
   1. `README.md`: objetivo, público, funcionalidades e stack.
   2. Requisitos funcionais.
   3. Regras de negócio.
   4. Requisitos não funcionais.
   5. Modelo de dados, arquitetura e API.
   6. Guia de design e logo.
   7. `.env.example` e comandos do projeto.
   8. `STYLEGUIDE.md`, `LICENSE`, `CHANGELOG.md` e cabeçalho da auditoria de segurança.
   9. Equipe: `.github/SECURITY.md`, `.github/CODEOWNERS`, `docs/qualidade/ci-cd.md` e `docs/operacao/monitoramento.md`.
3. Grave as respostas nos arquivos ao final de cada bloco de perguntas.
4. Quando a resposta permitir deduzir outro campo, proponha o valor e peça confirmação. Não invente informações institucionais, números ou regras.
5. Pergunta sem resposta mantém a marcação `[PREENCHER]`.
6. Ao final, atualize a seção 3 e informe o que ainda está pendente.

## 5. Manutenção contínua da documentação

Toda mudança no projeto atualiza a documentação correspondente na mesma tarefa:

| Mudança | Arquivo a atualizar |
| --- | --- |
| Nova funcionalidade ou alteração de comportamento | `docs/requisitos/requisitos-funcionais.md` |
| Nova regra ou alteração de regra de negócio | `docs/requisitos/regras-de-negocio.md` |
| Nova meta de desempenho, segurança ou disponibilidade | `docs/requisitos/requisitos-nao-funcionais.md` |
| Decisão de arquitetura ou troca de tecnologia | novo arquivo em `docs/adr/` |
| Nova tabela, coluna ou migration | `docs/dados/modelo-de-dados.md` |
| Novo endpoint ou alteração de contrato | `docs/api/openapi.yaml` |
| Nova variável de ambiente | `.env.example` |
| Novo comando, dependência ou pré-requisito | `README.md` |
| Mudança visual ou novo componente | `docs/design/guia-de-design.md` |
| Novo arquivo visual | `docs/assets/README.md` (inventário) |
| Nova versão | `docs/CHANGELOG.md` |

Se um arquivo da tabela da seção 3 deixar de estar completo, altere o status para `Pendente` e avise o usuário.

## 6. Comandos do projeto

```bash
<instalar>     # ex.: npm ci
<dev>          # ex.: npm run dev
<lint>         # ex.: npm run lint
<testes>       # ex.: npm test
<build>        # ex.: npm run build
```

Execute lint e testes antes de considerar uma tarefa concluída.

## 7. Regras obrigatórias

- Siga `docs/padroes/STYLEGUIDE.md` e `agents/formatacao.md` em todo código.
- Siga `agents/redacao.md` em todo texto: documentação, comentários, commits e mensagens.
- Siga o fluxo de branches e o padrão de commits de `docs/padroes/CONTRIBUTING.md`: `tipo: descrição curta`.
- Não faça commit nem push sem autorização explícita. Analise o `git diff` antes de qualquer commit.
- Não adicione coautor, assinatura ou menção à IA em commits, pull requests, issues ou arquivos, salvo pedido explícito do usuário. Isso inclui linhas `Co-Authored-By:` e textos como "Generated with Claude Code". O autor do commit é sempre o usuário configurado no Git.
- Não descarte alterações existentes.
- Não introduza dependências, frameworks ou mudanças estruturais desnecessárias.
- Não remova funcionalidades nem altere regras de negócio sem pedido explícito.
- Validações e permissões ficam sempre no backend.
- Não coloque segredos no código. Use variáveis de ambiente e atualize o `.env.example`.
- Não exiba credenciais, tokens ou dados pessoais em respostas, logs ou commits.
- Não invente requisitos. Informação ausente é perguntada ao usuário.
- Toda regra de negócio nova ou alterada precisa de teste.
- Arquivos novos ficam dentro da pasta correspondente. A raiz contém apenas `README.md`, `AGENTS.md`, `CLAUDE.md`, `LICENSE` e os arquivos de configuração (`.env.example`, `.gitignore`, `.editorconfig`).

## 8. Agentes especializados

| Agente | Arquivo | Quando usar |
| --- | --- | --- |
| Formatação | `agents/formatacao.md` | Ao criar, editar ou formatar código |
| Redação | `agents/redacao.md` | Ao escrever documentação, comentários e mensagens |
| Design | `agents/design.md` | Ao criar ou alterar interfaces e ao gerar favicon e ícones |
| Performance | `agents/otimizacao-performance.md` | Em auditoria e otimização de velocidade |
| Segurança | `agents/auditoria-seguranca.md` | Em auditoria de segurança e correções |

## 9. Logo, favicon e ícones

Quando houver uma logo em `docs/assets/logo/` e faltarem os arquivos de `docs/assets/favicon/`, gere o favicon e os ícones conforme a seção "Geração de favicon e ícones" de `agents/design.md`. O usuário fornece apenas a logo original.

## 10. Ao terminar uma tarefa

- Informe os arquivos alterados e o motivo.
- Informe os testes executados e o resultado, inclusive falhas.
- Liste o que ficou pendente ou não pôde ser verificado.
- Confirme que a documentação afetada foi atualizada (seção 5).
