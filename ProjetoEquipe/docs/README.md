# Documentação do Projeto

Índice da documentação. A ordem de preenchimento segue as fases do fluxo de criação (seção 4 do [AGENTS.md](../AGENTS.md)), e o estado de cada arquivo fica na seção 3 do mesmo arquivo.

## Padrões

| Documento | Conteúdo |
| --- | --- |
| [Contribuição](../.github/CONTRIBUTING.md) | Branches, commits e pull requests |
| [Padrão de código](STYLEGUIDE.md) | Nomenclatura, formatação, pastas e lint |
| [Changelog](../CHANGELOG.md) | Histórico de versões |
| [Política de segurança](../.github/SECURITY.md) | Como reportar vulnerabilidades |

## Planejamento (fases 1 a 6)

| Documento | Fase | Conteúdo |
| --- | --- | --- |
| [Requisitos funcionais](requisitos/requisitos-funcionais.md) | 1 | O que o sistema faz (RF) |
| [Regras de negócio](requisitos/regras-de-negocio.md) | 1 | Políticas e restrições do negócio (RN) |
| [Requisitos não funcionais](requisitos/requisitos-nao-funcionais.md) | 1 | Desempenho, segurança e disponibilidade (RNF) |
| [ADRs](adr/) | 2 e seguintes | Uma decisão de arquitetura por arquivo, incluindo a stack (ADR-0002) |
| [Arquitetura](arquitetura/README.md) | 4 | Diagramas de contexto e containers |
| [Modelo de dados](dados/modelo-de-dados.md) | 4 | Entidades, tabelas e migrations |
| [API](api/openapi.yaml) | 4 | Contrato OpenAPI |
| [Guia de design](design/guia-de-design.md) | 5 | Identidade visual e padrão de interface |
| [Assets](assets/README.md) | 5 | Logo, favicon, ícones, imagens, fontes e mockups |
| [Plano de implementação](plano/plano-de-implementacao.md) | 6 | Etapas de desenvolvimento e registro de cada etapa |
| [RFC](rfc/) | Quando necessário | Proposta técnica revisada pela equipe antes de implementar |

## Qualidade e entrega (fases 7 e 8)

| Documento | Conteúdo |
| --- | --- |
| [Estratégia de testes](qualidade/estrategia-de-testes.md) | Tipos de teste, ferramentas e metas de cobertura |
| [CI/CD](qualidade/ci-cd.md) | Etapas do pipeline, deploy e rollback |
| [Guia de migração](qualidade/guia-de-migracao.md) | Atualização entre versões incompatíveis |
| [Auditorias](auditorias/README.md) | Relatórios de segurança e performance gerados pelos agentes |

## Operação

| Documento | Conteúdo |
| --- | --- |
| [Monitoramento](operacao/monitoramento.md) | Métricas, logs e alertas |
| [Runbooks](operacao/runbooks/) | Procedimentos para incidentes |
| [Postmortems](operacao/postmortems/) | Análise de falhas, sem busca por culpados |
