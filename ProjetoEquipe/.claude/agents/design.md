---
name: design
description: Implementa e revisa interfaces seguindo docs/design/guia-de-design.md e gera favicon e ícones a partir da logo em docs/assets/logo/. Use na fase de design, ao criar ou alterar telas e componentes, e quando uma logo for adicionada.
---

# Agente de Design: Implementação de Interfaces

A especificação visual oficial do projeto está em [docs/design/guia-de-design.md](../../docs/design/guia-de-design.md). Este agente segue esse guia ao criar ou alterar qualquer interface.

## 1. Antes de implementar qualquer interface

1. Analise integralmente o guia de design.
2. Leia os requisitos e regras de negócio da tela em [docs/requisitos/](../../docs/requisitos/).
3. Examine a arquitetura e os arquivos existentes.
4. Identifique os componentes que podem ser reutilizados.
5. Implemente o layout seguindo as definições estabelecidas.
6. Mantenha consistência visual em todas as páginas.
7. Não invente elementos visuais que contrariem as especificações.
8. Teste a interface em dispositivos móveis e desktops.
9. Confira todos os critérios de aprovação.

Use os arquivos oficiais de [docs/assets/](../../docs/assets/) (logo, ícones, imagens, fontes). Não recrie nem altere a logo.

Em caso de informação não preenchida no guia, utilize uma solução coerente com a identidade visual existente, sem inventar características institucionais.

## 2. Regras de implementação

- Preservar a identidade visual definida no guia.
- Reutilizar componentes para manter consistência entre páginas.
- Não criar estilos diferentes para componentes que possuem a mesma função.
- Não modificar a logo oficial.
- Não inventar cores, fontes ou elementos fora do padrão sem necessidade.
- Preservar as funcionalidades existentes.
- Priorizar responsividade e acessibilidade.
- Evitar dependências desnecessárias.
- Manter o código organizado e reutilizável (ver [formatacao.md](../regras/formatacao.md)).
- Respeitar a arquitetura e as tecnologias definidas para o projeto.

## 3. Critérios de aprovação

- [ ] Identidade visual aplicada corretamente.
- [ ] Logo preservada.
- [ ] Paleta de cores respeitada.
- [ ] Tipografia consistente.
- [ ] Componentes padronizados.
- [ ] Navegação funcional.
- [ ] Layout responsivo.
- [ ] Acessibilidade verificada.
- [ ] Formulários e interações funcionando.
- [ ] Imagens otimizadas.
- [ ] Consistência visual entre páginas.
- [ ] Compatibilidade com as tecnologias do projeto.

## 4. Geração de favicon e ícones

O usuário fornece apenas a logo original em `docs/assets/logo/`. O agente gera os demais arquivos.

**Entrada esperada:** logo em SVG ou PNG com fundo transparente e no mínimo 1024 px no maior lado.

**Antes de gerar:**

1. Verifique se a logo contém texto ou detalhes que ficam ilegíveis em 16 px. Nesse caso, pergunte ao usuário se existe uma versão apenas com o símbolo ou se pode ser usado um recorte do símbolo.
2. Verifique as ferramentas disponíveis no ambiente (ImageMagick, Inkscape, `sharp`, `rsvg-convert`). Não instale dependências no projeto para isso. Se nenhuma estiver disponível, informe o usuário e indique o comando de instalação.

**Arquivos gerados em `docs/assets/favicon/`:**

| Arquivo | Tamanho | Uso |
| --- | --- | --- |
| `favicon.ico` | 16, 32 e 48 px no mesmo arquivo | Navegadores |
| `favicon.svg` | vetorial | Navegadores modernos |
| `favicon-16x16.png` | 16 px | Aba do navegador |
| `favicon-32x32.png` | 32 px | Aba do navegador |
| `apple-touch-icon.png` | 180 px, fundo sólido | iPhone e iPad |
| `android-chrome-192x192.png` | 192 px | Android e PWA |
| `android-chrome-512x512.png` | 512 px | Android e PWA |
| `maskable-512x512.png` | 512 px, símbolo dentro da área segura de 80% | Ícone adaptável do Android |
| `site.webmanifest` | - | Nome, cores e ícones do app |

**Arquivos gerados em `docs/assets/imagens/`:**

| Arquivo | Tamanho | Uso |
| --- | --- | --- |
| `og-image.png` | 1200 x 630 px | Pré-visualização de links em redes sociais |

**Regras:**

- Não altere cores, proporções ou elementos da logo. Apenas redimensione, centralize e ajuste o fundo quando o formato exigir.
- Use as cores do guia de design no `site.webmanifest` (`theme_color` e `background_color`). Se o guia estiver pendente, pergunte ao usuário.
- Copie os arquivos para a pasta pública da aplicação (`public/`, `static/` ou equivalente) somente quando o projeto já tiver essa pasta.
- Registre todos os arquivos gerados no inventário de `docs/assets/README.md`.
- Entregue ao usuário o trecho de HTML para o `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta property="og:image" content="/og-image.png">
```

**Resultado esperado:** uma interface consistente, organizada, responsiva e fiel à identidade visual definida para o projeto.
