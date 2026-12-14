# Modelos de Projeto

Modelos padrão para iniciar um novo projeto. Copie a pasta do modelo adequado e preencha os campos marcados.

| Modelo | Para quando | O que tem a mais |
| --- | --- | --- |
| [ProjetoEquipe](ProjetoEquipe/) | Projeto com mais de uma pessoa | Git Flow, PR com aprovação, CODEOWNERS, templates de PR/issue, SECURITY.md, Design Docs/RFC, CI/CD, guia de migração, monitoramento, runbooks e postmortems |
| [ProjetoSolo](ProjetoSolo/) | Projeto feito sozinho | Versão enxuta: trunk-based (só `main`), sem aprovação de PR, autochecklist antes do push |

**Os dois compartilham:** README, padrão de commits, STYLEGUIDE, `.env.example`, `.gitignore`, `.editorconfig`, CHANGELOG, LICENSE, AGENTS.md/CLAUDE.md, os 4 agentes (formatação, design, performance, segurança) e os documentos de requisitos funcionais, não funcionais e regras de negócio.

```bash
cp -r ProjetoSolo ~/projetos/meu-novo-projeto
```
