# Monitoramento

## Métricas

| Métrica | Fonte | Meta (RNF) | Alerta quando |
| --- | --- | --- | --- |
| Latência p95 da API | APM / OpenTelemetry | < 300 ms | > 500 ms por 5 min |
| Taxa de erro 5xx | APM | < 1% | > 2% por 5 min |
| Disponibilidade | Uptime check | ≥ 99,5% | Falha em 2 checagens seguidas |
| CPU / memória | Infra | < 70% | > 85% por 10 min |
| Conexões do banco | Banco | < 80% do pool | > 90% |
| Fila de jobs pendentes | Fila | < [N] | > [N] por 15 min |
| Web Vitals (LCP, INP, CLS) | RUM | LCP < 2,5 s | p75 acima da meta por 1 dia |

## Logs

- Formato JSON, com `timestamp`, `nivel`, `mensagem`, `request_id`, `usuario_id` (quando houver).
- Retenção: [definir] dias.
- Sem dados sensíveis (ver STYLEGUIDE).

## Alertas

| Severidade | Canal | Tempo de resposta |
| --- | --- | --- |
| SEV1 — sistema fora | telefone + chat | 15 min |
| SEV2 — funcionalidade crítica degradada | chat | 1 h |
| SEV3 — problema sem impacto imediato | ticket | próximo dia útil |

Cada alerta aponta para um runbook em [runbooks/](runbooks/).

## Dashboards

- [link do dashboard principal]
