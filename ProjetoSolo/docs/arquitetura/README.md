# Arquitetura

Diagramas no modelo [C4](https://c4model.com/), escritos como código (Mermaid) para serem versionados e revisados em PR.

## Nível 1 — Contexto

```mermaid
flowchart LR
  usuario([Usuário]) -->|usa| sistema[Sistema<br/>Nome do Projeto]
  admin([Administrador]) -->|gerencia| sistema
  sistema -->|envia e-mails| email[(Serviço de e-mail)]
  sistema -->|processa pagamentos| pagamento[(Gateway de pagamento)]
```

## Nível 2 — Containers

```mermaid
flowchart LR
  usuario([Usuário]) --> web[Frontend Web]
  web -->|HTTPS/JSON| api[API Backend]
  api --> db[(Banco de dados)]
  api --> cache[(Cache / Redis)]
  api --> fila[[Fila de jobs]]
  fila --> worker[Worker]
```

## Nível 3 — Componentes

Detalhe os componentes internos dos containers mais críticos conforme o projeto evoluir.

## Decisões

As decisões que moldam esta arquitetura estão em [../adr/](../adr/).
