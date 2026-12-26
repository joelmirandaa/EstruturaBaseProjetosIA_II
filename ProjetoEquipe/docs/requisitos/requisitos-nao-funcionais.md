# Requisitos Não Funcionais (RNF)

Descrevem **como** o sistema deve se comportar: qualidade, restrições técnicas e operacionais. Sempre que possível, use números mensuráveis.

## Resumo

| ID | Categoria | Requisito | Métrica / meta |
| --- | --- | --- | --- |
| RNF-001 | Desempenho | Tempo de resposta da API | p95 < 300 ms |
| RNF-002 | Desempenho | Carregamento de página | LCP < 2,5 s em 4G |
| RNF-003 | Segurança | Senhas armazenadas com hash forte | bcrypt/argon2 |
| RNF-004 | Segurança | Comunicação criptografada | HTTPS/TLS 1.2+ obrigatório |
| RNF-005 | Disponibilidade | Uptime mensal | ≥ 99,5% |
| RNF-006 | Escalabilidade | Usuários simultâneos | [PREENCHER] sem degradação |
| RNF-007 | Usabilidade | Responsivo | Celular, tablet e desktop |
| RNF-008 | Acessibilidade | Padrão de acessibilidade | WCAG 2.1 AA |
| RNF-009 | Compatibilidade | Navegadores | 2 últimas versões de Chrome, Safari, Firefox, Edge |
| RNF-010 | Manutenibilidade | Cobertura de testes | ≥ 80% nas regras de negócio |
| RNF-011 | Privacidade | Conformidade legal | LGPD |
| RNF-012 | Observabilidade | Logs e rastreamento | Logs estruturados + ID de correlação |
| RNF-013 | Recuperação | Backup do banco | Diário, retenção de 30 dias, RPO 24h / RTO 4h |

## Detalhamento

<!-- Use este bloco quando o requisito precisar de mais contexto

### RNF-000: Nome
- **Categoria:**
- **Descrição:**
- **Métrica / meta:**
- **Como verificar:** (teste de carga, Lighthouse, auditoria...)
- **Requisitos funcionais impactados:**
-->
