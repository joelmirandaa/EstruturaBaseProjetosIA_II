# Redação de Documentação

Regras para qualquer texto escrito no projeto: arquivos `.md`, comentários, mensagens de commit, descrições de PR, mensagens de erro e textos de interface. O objetivo é um texto formal, objetivo e técnico, sem as marcas típicas de texto gerado por IA.

## 1. Tom e nível técnico

- Linguagem formal, em português do Brasil, seguindo a norma culta.
- Texto técnico, mas compreensível por um desenvolvedor que acabou de entrar no projeto. Explique siglas na primeira ocorrência.
- Frases curtas e diretas, preferencialmente na voz ativa.
- Uma ideia por parágrafo. Parágrafos com no máximo quatro linhas.
- Use números e critérios verificáveis no lugar de adjetivos: "responde em menos de 300 ms", e não "responde rapidamente".
- Mantenha a mesma palavra para o mesmo conceito em todo o projeto.

## 2. Proibido

- Emojis e símbolos decorativos (por exemplo ✅, ❌, ⚠️, 🚀, 👉).
- Travessão (—) e meia-risca (–). Use vírgula, dois-pontos, parênteses ou uma nova frase.
- Pontos de exclamação.
- Frases de abertura e encerramento sem conteúdo: "Vamos lá", "Neste documento você vai descobrir", "Espero que ajude", "Em resumo", "Em conclusão".
- Expressões de efeito e exageros: "poderoso", "robusto", "incrível", "perfeito", "mágico", "de forma simples e eficiente", "levar ao próximo nível", "mergulhar".
- Muletas como "é importante notar que", "vale ressaltar que", "basicamente", "simplesmente".
- Perguntas retóricas.
- Negrito em excesso. Use negrito apenas para o termo que o leitor precisa encontrar rapidamente, no máximo uma vez por parágrafo.
- Repetir no final o que já foi dito no início.

## 3. Estrutura

- Comece pelo essencial: o que é, para que serve e como usar.
- Títulos curtos e descritivos, sem pontuação final.
- Use listas apenas para itens paralelos (passos, requisitos, opções). Explicações vão em texto corrido.
- Use tabelas para comparações e referências com mais de dois atributos.
- Passos que precisam ser seguidos em ordem usam lista numerada.
- Comandos, caminhos, nomes de arquivos, variáveis e valores vão entre crases.
- Blocos de código sempre com a linguagem identificada.

## 4. Exemplos

| Evitar | Preferir |
| --- | --- |
| 🚀 Bem-vindo ao projeto! Aqui você vai encontrar tudo o que precisa. | Este repositório contém a API de pedidos e o painel administrativo. |
| O sistema é super rápido e robusto — perfeito para escalar! | A API atende 500 requisições por segundo com p95 abaixo de 300 ms. |
| É importante notar que você deve configurar o `.env`. | Configure o arquivo `.env` antes de iniciar a aplicação. |
| Em resumo, seguindo esses passos tudo vai funcionar. | (remover; o texto termina no último passo) |

## 5. Verificação antes de entregar

- [ ] Nenhum emoji, travessão ou ponto de exclamação.
- [ ] Nenhuma frase de abertura ou encerramento sem conteúdo.
- [ ] Afirmações de desempenho, prazo ou qualidade têm número ou critério.
- [ ] Termos consistentes com o restante da documentação.
- [ ] O texto pode ser reduzido sem perder informação? Se sim, reduza.
