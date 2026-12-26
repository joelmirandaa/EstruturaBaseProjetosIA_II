# Documentação do Projeto

Índice da documentação técnica. O estado de preenchimento de cada arquivo é mantido na seção 3 do [AGENTS.md](../AGENTS.md).

## Padrões

| Documento | Para quê |
| --- | --- |
| [Padrão de contribuição](padroes/CONTRIBUTING.md) | Branches, commits e pull requests |
| [Padrão de código](padroes/STYLEGUIDE.md) | Nomenclatura, formatação, pastas e lint |
| [Changelog](CHANGELOG.md) | Histórico de versões |
| [Política de segurança](../.github/SECURITY.md) | Como reportar vulnerabilidades |

## Antes de programar (planejamento)

| Documento | Para quê |
| --- | --- |
| [Requisitos funcionais](requisitos/requisitos-funcionais.md) | O que o sistema faz (RF-xxx) |
| [Requisitos não funcionais](requisitos/requisitos-nao-funcionais.md) | Como o sistema deve se comportar (RNF-xxx) |
| [Regras de negócio](requisitos/regras-de-negocio.md) | Políticas e restrições do negócio (RN-xxx) |
| [Design Docs / RFC](design-docs/) | Proposta técnica antes de implementar |
| [ADRs](adr/) | Uma decisão de arquitetura por arquivo |
| [Arquitetura (C4)](arquitetura/README.md) | Diagramas de contexto, containers e componentes |
| [Especificação de API](api/openapi.yaml) | Contrato OpenAPI (API-first) |
| [Modelo de dados](dados/modelo-de-dados.md) | Diagrama ER, tabelas, migrations |
| [Guia de design](design/guia-de-design.md) | Identidade visual e padrão de interface |
| [Assets](assets/README.md) | Logo, imagens, ícones, fontes e mockups |

## Qualidade e entrega

| Documento | Para quê |
| --- | --- |
| [Estratégia de testes](qualidade/estrategia-de-testes.md) | Unitário, integração, E2E e meta de cobertura |
| [Pipeline CI/CD](qualidade/ci-cd.md) | O que roda em cada etapa |
| [Guia de migração](qualidade/guia-de-migracao.md) | Como atualizar em breaking changes |

## Operação (depois do deploy)

| Documento | Para quê |
| --- | --- |
| [Monitoramento](operacao/monitoramento.md) | Métricas, logs e alertas |
| [Runbooks](operacao/runbooks/) | Passo a passo para incidentes |
| [Postmortems](operacao/postmortems/) | Análise de falhas sem buscar culpados |

## Auditorias (geradas pelos agentes)

- `auditoria-seguranca.md`: gerado por [agents/auditoria-seguranca.md](../agents/auditoria-seguranca.md)
- `auditoria-performance.md`: gerado por [agents/otimizacao-performance.md](../agents/otimizacao-performance.md)
