# Política de Segurança

## Versões suportadas

| Versão | Suporte              |
| ------ | -------------------- |
| 1.x    | ✅ Correções de segurança |
| < 1.0  | ❌                   |

## Como reportar uma vulnerabilidade

**Não abra issue pública** para vulnerabilidades.

1. Envie um e-mail para **[seguranca@exemplo.com]** com o assunto `[SEGURANÇA] <resumo>`.
2. Inclua: descrição, passos para reproduzir, impacto estimado e, se possível, uma sugestão de correção.
3. Prazo de resposta: confirmação em até **2 dias úteis**; avaliação inicial em até **7 dias úteis**.
4. Pedimos que a divulgação pública aguarde a correção (divulgação coordenada).

## Práticas adotadas

- Segredos apenas em variáveis de ambiente / cofre de segredos; nunca no repositório.
- Dependências verificadas no CI (ex.: `npm audit`, Dependabot, `pip-audit`, `composer audit`).
- Validação de entradas e autorização sempre no backend.
- Auditorias periódicas seguindo [agents/auditoria-seguranca.md](agents/auditoria-seguranca.md); relatório em `docs/auditoria-seguranca.md`.
- Credencial vazada (inclusive no histórico do Git) é **rotacionada**, não apenas removida.
