# AGENTS.md

Instruções para agentes de IA (Claude Code, Codex, Cursor, Copilot e similares). Este arquivo vale para todas as tarefas do projeto e define o fluxo completo de criação, dos requisitos à entrega.

Modelo para projetos em equipe: Git Flow, pull requests com revisão e CODEOWNERS, conforme `.github/CONTRIBUTING.md`.

## 1. Inicialização obrigatória

Na primeira interação de cada sessão, ou quando o usuário digitar `/iniciar`, antes de qualquer tarefa:

1. Leia este arquivo por completo, `.claude/regras/redacao.md` e `.claude/regras/formatacao.md`.
2. Liste a estrutura de pastas do projeto.
3. Leia todos os arquivos `.md` de `README.md`, `docs/` e `.github/`, e o arquivo `.env.example`.
4. Verifique o preenchimento de cada arquivo conforme a seção 2 e atualize a tabela da seção 3.
5. Identifique a fase atual do fluxo de criação (seção 4): a primeira fase com arquivos pendentes.
6. Informe ao usuário, de forma resumida:
   - o que é o projeto, se o `README.md` já estiver preenchido;
   - a fase atual e os arquivos pendentes, com o que falta em cada um;
   - as duas formas de continuar: responder às perguntas do agente ou preencher os arquivos manualmente.

O desenvolvimento (fase 7) só começa com todas as fases anteriores concluídas, salvo autorização explícita do usuário. Nesse caso, registre na seção 3 quais arquivos ficaram pendentes.

## 2. Critério de arquivo pendente

Um arquivo está pendente quando contém pelo menos um dos itens abaixo:

- a marcação `[PREENCHER]` ou outro texto entre colchetes que indique valor a definir;
- marcadores entre `< >`, como `<comando de dev>`;
- campo com rótulo e sem valor, como `- Nome do projeto:`;
- datas no formato `AAAA-MM-DD`;
- valores de exemplo não substituídos, como `Nome do Projeto`, `exemplo.com`, `@org/time-dev` ou `[TITULAR DOS DIREITOS]`;
- tabela apenas com cabeçalho ou com linhas vazias.

Regras complementares:

- Arquivos `0000-template.md` e blocos dentro de comentários `<!-- -->` não entram na verificação.
- Campo que não se aplica ao projeto recebe `Não se aplica`, seguido do motivo. Nenhum campo fica vazio.
- Exemplos dos templates (RF-001, RN-001, tabelas de exemplo) são substituídos por conteúdo real ou removidos.

## 3. Estado da documentação

Tabela mantida pelo agente. Status possíveis: `Pendente`, `Preenchido`, `Não se aplica`.

| Arquivo | O que precisa ser preenchido | Fase | Status |
| --- | --- | --- | --- |
| `README.md` | Nome, descrição, funcionalidades, stack e comandos | 1, 2, 3 | Pendente |
| `docs/requisitos/requisitos-funcionais.md` | Requisitos funcionais (RF) | 1 | Pendente |
| `docs/requisitos/regras-de-negocio.md` | Regras de negócio (RN) | 1 | Pendente |
| `docs/requisitos/requisitos-nao-funcionais.md` | Metas de desempenho, segurança e disponibilidade (RNF) | 1 | Pendente |
| `docs/adr/0002-stack.md` | Stack escolhida e justificativa | 2 | Pendente |
| `docs/STYLEGUIDE.md` | Idioma do código e ferramentas de lint | 2 | Pendente |
| `.env.example` | Variáveis reais do projeto | 3 | Pendente |
| `LICENSE` | Ano, titular e tipo de licença | 3 | Pendente |
| `CHANGELOG.md` | URL do repositório e versão inicial | 3 | Pendente |
| `docs/qualidade/estrategia-de-testes.md` | Ferramentas de teste e metas de cobertura | 3 | Pendente |
| `docs/arquitetura/README.md` | Diagramas de contexto e containers | 4 | Pendente |
| `docs/dados/modelo-de-dados.md` | Entidades, tabelas e caminho das migrations | 4 | Pendente |
| `docs/api/openapi.yaml` | Endpoints e esquemas da API | 4 | Pendente |
| `docs/design/guia-de-design.md` | Identidade visual, componentes e páginas | 5 | Pendente |
| `docs/assets/logo/` | Logo oficial; favicon e ícones são gerados pelo agente | 5 | Pendente |
| `docs/plano/plano-de-implementacao.md` | Tipo de entrega e etapas de desenvolvimento | 6 | Pendente |
| `.claude/agents/seguranca.md` | Cabeçalho: projeto, stack e gateway de pagamento | 8 | Pendente |
| `.github/SECURITY.md` | E-mail de contato e versões suportadas | 3 | Pendente |
| `.github/CODEOWNERS` | Usuários e times responsáveis por cada pasta | 3 | Pendente |
| `docs/qualidade/ci-cd.md` | Comandos e gatilhos do pipeline | 3 | Pendente |
| `docs/operacao/monitoramento.md` | Métricas, alertas e painéis | 8 | Pendente |

## 4. Fluxo de criação do projeto

O projeto é construído em oito fases, nesta ordem. Cada fase depende das anteriores.

### Regras para todas as fases

- Faça no máximo cinco perguntas por vez, objetivas e numeradas.
- Quando o usuário não souber responder uma questão técnica, proponha a opção mais adequada, com justificativa curta e uma alternativa, e peça confirmação.
- Grave as respostas nos arquivos ao final de cada bloco de perguntas. Não acumule respostas apenas na conversa.
- Não invente informações institucionais, números ou regras de negócio. Pergunta sem resposta mantém `[PREENCHER]`.
- Ao concluir uma fase, apresente o resumo do que foi registrado e peça autorização para iniciar a próxima.
- Antes de executar qualquer ação que crie ou altere código, informe de forma objetiva **o que será feito** e **o que não será feito** nessa ação, e aguarde a autorização.

### Fase 1: Visão e requisitos

1. Pergunte o objetivo do projeto, o público, o tipo de entrega (site, sistema web, API, aplicativo Android ou iOS, desktop) e as funcionalidades principais.
2. Registre a visão no `README.md` (seção Sobre).
3. Detalhe cada funcionalidade como requisito funcional, com fluxo e critérios de aceite.
4. Identifique as regras de negócio por trás de cada requisito.
5. Defina os requisitos não funcionais com metas mensuráveis.

**Concluída quando:** `README.md` (Sobre) e os três arquivos de `docs/requisitos/` estão preenchidos.

### Fase 2: Stack

1. Com base no tipo de entrega e nos requisitos, proponha a stack: linguagem, framework de frontend e backend, banco de dados, hospedagem e, para aplicativos, a forma de gerar o pacote (por exemplo, APK).
2. Apresente a justificativa e uma alternativa para cada escolha. Respeite preferências do usuário.
3. Registre a decisão em `docs/adr/0002-stack.md`, a tabela de stack no `README.md` e as ferramentas de lint e o idioma do código em `docs/STYLEGUIDE.md`.

**Concluída quando:** a stack está confirmada pelo usuário e registrada.

### Fase 3: Ambiente e pré-requisitos

1. Defina e registre:
   - versão da linguagem e gerenciador de pacotes, fixados em arquivo de versão (`.nvmrc`, `.tool-versions` ou equivalente);
   - Git: `.gitignore` ajustado à stack e branch inicial;
   - Docker: uso ou não, e quais serviços (banco, cache);
   - banco de dados local e forma de criação;
   - variáveis de ambiente no `.env.example`;
   - comandos de instalação, desenvolvimento, lint, testes e build, no `README.md` e na seção 6 deste arquivo;
   - ferramentas de teste em `docs/qualidade/estrategia-de-testes.md`;
   - `LICENSE` e `CHANGELOG.md`;
   - `.github/CODEOWNERS`, `.github/SECURITY.md`, branch `develop` e o workflow `.github/workflows/ci.yml` com lint, testes e build;
   - `docs/qualidade/ci-cd.md` com os comandos reais do pipeline.
2. Não instale nada nesta fase. A instalação acontece na etapa 1 do plano (fase 7).

**Concluída quando:** todos os arquivos da fase 3 na seção 3 estão preenchidos.

### Fase 4: Arquitetura, dados e API

1. Desenhe os diagramas de contexto e containers em `docs/arquitetura/README.md`.
2. Modele entidades, tabelas e relacionamentos em `docs/dados/modelo-de-dados.md`, a partir dos requisitos e regras de negócio.
3. Se houver API, escreva o contrato em `docs/api/openapi.yaml` antes do código. Se não houver, marque como `Não se aplica`.
4. Registre decisões relevantes em novos ADRs.

**Concluída quando:** arquitetura, modelo de dados e API estão preenchidos ou marcados como `Não se aplica`.

### Fase 5: Design

1. Preencha `docs/design/guia-de-design.md` com perguntas sobre identidade visual, cores, tipografia, componentes, navegação e páginas. Projetos sem interface marcam o guia como `Não se aplica`.
2. Peça ao usuário a logo e oriente a colocá-la em `docs/assets/logo/`.
3. Com a logo disponível, use o agente `.claude/agents/design.md` para gerar favicon e ícones.

**Concluída quando:** o guia de design e a logo estão preenchidos ou marcados como `Não se aplica`.

### Fase 6: Plano de implementação

1. Gere `docs/plano/plano-de-implementacao.md` com as etapas de desenvolvimento, os requisitos atendidos por cada uma e a ordem de execução.
2. Apresente o plano e peça autorização para iniciar a fase 7.

**Concluída quando:** o usuário aprova o plano.

### Fase 7: Desenvolvimento

1. Execute uma etapa do plano por vez.
2. Antes de cada etapa, informe o que será feito e o que não será feito, e aguarde a autorização.
3. Todo código fica em `src/`, conforme `src/README.md`. Testes ficam ao lado do código ou em `tests/`.
4. Ao concluir a etapa, execute lint e testes, registre o resultado no plano (seção Registro das etapas) e atualize a documentação conforme a seção 5.
5. Proponha a mensagem de commit no padrão do projeto e aguarde autorização para o commit.
6. Cada etapa é desenvolvida em uma branch `feature/` própria. Ao concluir, proponha o pull request para `develop` com o template de `.github/pull_request_template.md`.

**Concluída quando:** todas as etapas do plano estão com status `Concluída`.

### Fase 8: Entrega

1. Execute a auditoria de segurança com `.claude/agents/seguranca.md` e a de performance com `.claude/agents/performance.md`. Corrija os itens críticos e altos antes da entrega.
2. Gere o artefato final conforme o tipo de entrega: build do site ou sistema, imagem Docker, APK ou instalador.
3. Atualize:
   - `README.md` com instruções reais de instalação, uso e deploy;
   - `CHANGELOG.md` com a versão `1.0.0`;
   - `docs/operacao/monitoramento.md` e um runbook inicial em `docs/operacao/runbooks/`;
4. Verifique a seção 3 e informe ao usuário qualquer arquivo ainda pendente.

**Concluída quando:** o artefato final foi gerado e não há pendências críticas.

## 5. Manutenção contínua da documentação

Depois da entrega, toda mudança no projeto atualiza a documentação correspondente na mesma tarefa:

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
| Nova versão | `CHANGELOG.md` |

Se um arquivo da seção 3 deixar de estar completo, altere o status para `Pendente` e avise o usuário.

## 6. Comandos do projeto

Preenchidos na fase 3.

```bash
<instalar>     # ex.: npm ci
<dev>          # ex.: npm run dev
<lint>         # ex.: npm run lint
<testes>       # ex.: npm test
<build>        # ex.: npm run build
```

## 7. Regras obrigatórias

- Siga `.claude/regras/formatacao.md` e `docs/STYLEGUIDE.md` em todo código.
- Siga `.claude/regras/redacao.md` em todo texto: documentação, comentários, commits e mensagens.
- Siga o fluxo de branches e o padrão de commits de `.github/CONTRIBUTING.md`: `tipo: descrição curta`.
- Não faça commit nem push sem autorização explícita. Analise o `git diff` antes de qualquer commit.
- Não adicione coautor, assinatura ou menção à IA em commits, pull requests, issues ou arquivos, salvo pedido explícito do usuário. Isso inclui linhas `Co-Authored-By:` e textos como "Generated with Claude Code". O autor do commit é sempre o usuário configurado no Git.
- Não descarte alterações existentes.
- Não introduza dependências, frameworks ou mudanças estruturais fora da stack registrada em `docs/adr/0002-stack.md`.
- Não remova funcionalidades nem altere regras de negócio sem pedido explícito.
- Validações e permissões ficam sempre no backend.
- Não coloque segredos no código. Use variáveis de ambiente e atualize o `.env.example`.
- Não exiba credenciais, tokens ou dados pessoais em respostas, logs ou commits.
- Toda regra de negócio nova ou alterada precisa de teste.

## 8. Estrutura de pastas

| Local | Conteúdo |
| --- | --- |
| Raiz | `README.md`, `AGENTS.md`, `CHANGELOG.md`, `LICENSE`, `.env.example`, `.gitignore`, `.editorconfig` e os arquivos de configuração exigidos pela stack (`package.json`, `docker-compose.yml` e similares) |
| `src/` | Código-fonte da aplicação |
| `tests/` | Testes de integração e E2E |
| `docs/` | Documentação: requisitos, ADRs, arquitetura, dados, API, design, assets, qualidade, plano e auditorias |
| `docs/assets/` | Logo, favicon, ícones, imagens, fontes e mockups |
| `.github/` | Contribuição, segurança, CODEOWNERS, templates de PR e issue, workflows de CI |
| `docs/rfc/` | Propostas técnicas revisadas antes da implementação |
| `docs/operacao/` | Monitoramento, runbooks e postmortems |
| `.claude/` | Configuração dos agentes: `CLAUDE.md`, regras, subagentes, comandos e `settings.json` |

Arquivo novo vai para a pasta correspondente. Não crie arquivos soltos na raiz além dos listados acima.

## 9. Regras e agentes especializados

| Tipo | Arquivo | Quando usar |
| --- | --- | --- |
| Regra | `.claude/regras/formatacao.md` | Sempre, ao criar, editar ou formatar código |
| Regra | `.claude/regras/redacao.md` | Sempre, ao escrever qualquer texto |
| Agente | `.claude/agents/design.md` | Fase 5, alterações de interface e geração de favicon e ícones |
| Agente | `.claude/agents/performance.md` | Fase 8 e sempre que houver lentidão |
| Agente | `.claude/agents/seguranca.md` | Fase 8 e alterações em autenticação, permissões ou pagamentos |

No Claude Code, os arquivos de `.claude/agents/` são subagentes e as regras são carregadas por `.claude/CLAUDE.md`. Em outras ferramentas, leia o arquivo indicado antes da tarefa correspondente.

## 10. Ao terminar uma tarefa

- Informe os arquivos alterados e o motivo.
- Informe os testes executados e o resultado, inclusive falhas.
- Liste o que ficou pendente ou não pôde ser verificado.
- Confirme que a documentação afetada foi atualizada (seção 5).
