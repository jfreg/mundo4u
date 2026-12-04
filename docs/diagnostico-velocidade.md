# Diagnóstico de velocidade — home atual

Medido em 04/12/2026, uma carga da home no navegador (desktop).

## Números

| Métrica | Valor |
|---|---|
| Peso total baixado | ~9 MB |
| Arquivos carregados | 115 |
| Imagens | 27 arquivos, ~7,5 MB |
| Scripts | 45 arquivos, ~630 KB |
| CSS | 10 arquivos, ~690 KB |
| Resposta do servidor (TTFB) | ~30 ms (cache do WP Rocket funcionando) |
| Carga completa (evento load) | ~3 s numa conexão boa |

Conclusão: o servidor é rápido; **o problema é o peso das páginas**. Não é necessário trocar de hospedagem.

## O que mais pesa

1. **Artes das promoções em PNG** (`/wp-content/uploads/2023/10/*-Post-Jan-2026-819x1024.png`):
   1 a 1,3 MB cada, algumas baixadas duas vezes por causa do carrossel. Somam ~5 MB.
2. **Slides do hero** (`slide-1.jpg`, `slide-2.jpg`) e fotos dos destinos: 180–470 KB cada.
3. **reCAPTCHA do Google** (~350 KB) carregando na home, que não tem formulário.
4. **Fonte de ícones do tema** (`Linearicons.ttf`, ~200 KB).
5. **Imagem puxada do site de demonstração do tema** (`aventura.templaza.net`): resto da instalação.

## Tema e plugins encontrados

- Tema: **Aventura** (ThemeForest) + `aventura-plugin`
- `js_composer` (WPBakery Page Builder)
- `revslider` (Slider Revolution 6.3.5)
- `contact-form-7` + `cf7-conditional-fields`
- `strong-testimonials`
- `creame-whatsapp-me` (botão de WhatsApp)
- `cookie-law-info` (banner de cookies)
- `wp-rocket` (cache)
- Terceiros: Google Tag Manager, Google Analytics, DoubleClick, Facebook Pixel, selo ICEF

## Problemas de conteúdo e links encontrados (não corrigidos)

- "Limeirck" → Limerick; "Atendemos à todo" → "a todo"; "Monte Claros" → "Montes Claros".
- Cartão **Irlanda** nos destinos aponta para a página da Inglaterra.
- Cartão **Canadá** aponta para a busca de universidades em vez da página do destino.
- Imagens sem texto alternativo (`alt`), o que prejudica acessibilidade e SEO.
