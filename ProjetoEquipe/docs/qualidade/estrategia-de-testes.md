# Estratégia de Testes

## Pirâmide

| Nível | O que cobre | Ferramenta (ex.) | Onde fica | Quando roda |
| --- | --- | --- | --- | --- |
| Unitário | Funções, services, regras de negócio isoladas | Vitest / Jest / Pytest / PHPUnit / JUnit | ao lado do código | pre-commit e CI |
| Integração | API + banco, integrações externas mockadas | Supertest / Testcontainers | `tests/integration` | CI |
| E2E | Fluxos críticos do usuário no navegador | Playwright / Cypress | `tests/e2e` | CI (develop/main) |
| Performance | Carga e estresse | k6 / Artillery | `tests/performance` | antes de releases |
| Segurança | Dependências, SAST | npm audit, Semgrep, Dependabot | — | CI |

## Metas de cobertura

- Regras de negócio (services/domínio): **≥ 80%**
- Projeto geral: **≥ 70%**
- PR não pode **diminuir** a cobertura total.

## O que sempre precisa de teste

- Toda regra de negócio (RN-xxx) tem ao menos um teste com o ID no nome: `RN-001: recusa e-mail duplicado`.
- Todo bug corrigido ganha um teste que reproduz o bug.
- Fluxos de autenticação, autorização e pagamento têm testes E2E.

## Boas práticas

- Padrão AAA (Arrange, Act, Assert); um comportamento por teste.
- Testes independentes entre si e determinísticos (sem depender de horário ou ordem).
- Dados de teste via factories/fixtures; nunca dados reais de produção.
