# src

Código-fonte da aplicação. Todo código de produção fica nesta pasta. A estrutura interna é criada pelo agente na fase de configuração do ambiente (seção 4 do `AGENTS.md`), conforme a stack escolhida, e registrada em `docs/adr/0002-stack.md`.

## Estrutura por tipo de entrega

| Entrega | Estrutura |
| --- | --- |
| Uma aplicação (site, sistema web, API ou app) | Código direto em `src/`, seguindo a convenção do framework |
| Mais de uma aplicação no mesmo repositório | Uma pasta por aplicação: `src/web/`, `src/api/`, `src/mobile/`, e `src/shared/` para código compartilhado |

## Organização interna recomendada

Organização por domínio (funcionalidade), conforme `docs/STYLEGUIDE.md`:

```
src/
├── config/        # leitura de variáveis de ambiente e configuração
├── modules/       # um diretório por domínio (usuarios, pedidos, pagamentos)
├── shared/        # utilitários, erros e middlewares compartilhados
└── main.*         # ponto de entrada
```

## Regras

- Arquivos de configuração exigidos pelo framework (`package.json`, `tsconfig.json`, `composer.json`, `pyproject.toml`, `Dockerfile`, `docker-compose.yml`) ficam na raiz do projeto, como manda a convenção de cada ferramenta.
- Arquivos públicos servidos sem processamento (favicon, `robots.txt`) ficam em `public/` ou na pasta equivalente do framework.
- Migrations e seeds seguem a convenção do framework. O caminho escolhido é registrado em `docs/dados/modelo-de-dados.md`.
- Testes unitários ficam ao lado do arquivo testado. Testes de integração e E2E ficam em `tests/`.
