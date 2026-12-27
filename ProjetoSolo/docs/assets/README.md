# Assets: Arquivos Visuais do Projeto

Arquivos visuais oficiais do projeto: logo, imagens, ícones, fontes e referências. São a **fonte original**. O código usa cópias otimizadas em `public/`, `static/` ou `src/assets/`, conforme a stack.

As regras de uso (cores, onde aplicar a logo, estilo de imagem) estão no [guia de design](../design/guia-de-design.md).

## Estrutura

| Pasta | O que guardar | Formatos preferidos |
| --- | --- | --- |
| [logo/](logo/) | Logo oficial e variações (horizontal, vertical, símbolo, monocromática, negativa) | SVG (original), PNG com fundo transparente |
| [favicon/](favicon/) | Favicon e ícones de app (PWA, Apple touch) | SVG, ICO, PNG 32/180/192/512 px |
| [icones/](icones/) | Ícones próprios que não vêm de biblioteca | SVG |
| [imagens/](imagens/) | Fotos, banners, ilustrações e imagens de fundo | WebP/AVIF para uso, JPG/PNG como original |
| [fontes/](fontes/) | Arquivos de fontes locais e a licença de cada uma | WOFF2 |
| [mockups/](mockups/) | Prints, wireframes e referências visuais das telas | PNG, PDF, link do Figma |

## Fluxo de criação

1. Coloque apenas a logo original em `logo/`, em SVG ou PNG com fundo transparente e no mínimo 1024 px.
2. Peça ao agente de IA para gerar o favicon e os ícones. Ele segue a seção "Geração de favicon e ícones" de [.claude/agents/design.md](../../.claude/agents/design.md).
3. O agente gera os arquivos de `favicon/` e a imagem `imagens/og-image.png`, registra tudo no inventário abaixo e entrega o trecho de HTML para a aplicação.

Os demais arquivos (imagens, ícones próprios, fontes e mockups) são adicionados conforme o projeto evolui.

## Padrão de nomes

`kebab-case`, sem acentos ou espaços, do geral para o específico:

```
logo-horizontal-colorida.svg
logo-simbolo-branco.svg
banner-home-desktop.webp
banner-home-mobile.webp
icone-carrinho.svg
favicon-512.png
```

## Regras

- Não altere a logo oficial: cores, proporção e espaçamento seguem o guia de design.
- Guarde o arquivo original em alta qualidade e gere versões otimizadas para o site.
- Imagens para web: WebP/AVIF, redimensionadas para o tamanho em que aparecem.
- Toda fonte, imagem ou ícone de terceiros precisa de licença de uso. Registre a origem na tabela abaixo.
- Não suba arquivos de trabalho gigantes (PSD, AI, vídeos brutos). Deixe um link para eles.

## Inventário

| Arquivo | Descrição | Origem / autor | Licença |
| --- | --- | --- | --- |
| `logo/logo-horizontal-colorida.svg` | Logo principal | [PREENCHER] | Própria |
