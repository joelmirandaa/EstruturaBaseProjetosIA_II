# Runbook — [Nome do incidente, ex.: API lenta]

- **Alerta que dispara:**
- **Severidade típica:**
- **Responsável:**

## Sintomas
O que o usuário ou o monitoramento observa.

## Diagnóstico
1. Verificar [dashboard X] — latência por endpoint.
2. Verificar consultas lentas no banco: `<comando>`.
3. Verificar uso de CPU/memória das instâncias.

## Mitigação
1. Se [condição], então [ação — ex.: reiniciar serviço Y].
2. Se recente deploy, fazer rollback (ver [ci-cd.md](../../qualidade/ci-cd.md#rollback)).

## Escalonamento
Quem acionar se não resolver em [N] minutos.

## Depois
Abrir postmortem se houve impacto ao usuário.
