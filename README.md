# Modelos de Projeto

Modelos padrão para iniciar um novo projeto. Copie a pasta do modelo adequado e preencha os campos marcados.

| Modelo | Para quando | O que tem a mais |
| --- | --- | --- |
| [ProjetoEquipe](ProjetoEquipe/) | Projeto com mais de uma pessoa | Git Flow, PR com aprovação, CODEOWNERS, templates de PR/issue, `.github/SECURITY.md`, Design Docs/RFC, CI/CD, guia de migração, monitoramento, runbooks e postmortems |
| [ProjetoSolo](ProjetoSolo/) | Projeto feito sozinho | Versão enxuta: trunk-based (só `main`), sem aprovação de PR, autochecklist antes do push |

**Os dois compartilham:**

- `AGENTS.md` com inicialização obrigatória: ao abrir o projeto, a IA lê a estrutura e os arquivos `.md`, lista os arquivos pendentes e conduz o preenchimento por entrevista antes de iniciar o desenvolvimento.
- Padrão de commits sem coautor da IA (regra no `AGENTS.md` e em `.claude/settings.json`).
- Agentes de formatação, redação, design, performance e segurança.
- `docs/padroes/` (CONTRIBUTING e STYLEGUIDE), requisitos funcionais, não funcionais, regras de negócio e `docs/assets/`, onde basta colocar a logo para a IA gerar favicon e ícones.
- Na raiz ficam apenas `README.md`, `AGENTS.md`, `CLAUDE.md`, `LICENSE` e os arquivos de configuração.

```bash
cp -r ProjetoSolo ~/projetos/meu-novo-projeto
```
