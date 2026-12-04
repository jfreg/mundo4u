# Plano

## Etapa 1 — ganho rápido (sem mudar o visual)

Objetivo: levar a home de ~9 MB para ~1,5 MB. Nada muda para a proprietária no painel.

- [ ] Backup completo (arquivos + banco) antes de qualquer mudança
- [ ] Converter as artes das promoções para WebP no tamanho exibido (~100–150 KB cada)
- [ ] Converter slides e fotos de destinos para WebP; ativar a conversão automática (WP Rocket/Imagify, ShortPixel ou similar)
- [ ] Garantir lazy loading nas imagens abaixo da primeira tela
- [ ] Trocar o Slider Revolution da home por uma imagem fixa (ou desativar o plugin, se não for usado em outras páginas)
- [ ] Carregar o reCAPTCHA só nas páginas com formulário
- [ ] Remover a referência a `aventura.templaza.net` (resto da demo do tema)
- [ ] Adiar scripts de terceiros (GTM, Facebook) no WP Rocket ("Delay JavaScript execution")
- [ ] Medir de novo (PageSpeed Insights, celular e desktop) e anotar aqui

## Etapa 2 — modernização mantendo o painel

- Trocar o tema Aventura + WPBakery por um **tema leve com o editor de blocos** (Kadence, GeneratePress ou tema próprio).
- Aplicar o visual do `prototipo/`.
- **Promoções** viram um tipo de conteúdo próprio no painel, com campos (preço, destino, programa, forma de pagamento, link). O cartão é montado automaticamente; acabam as artes pesadas.
- **Depoimentos**: manter um cadastro no painel (o atual `strong-testimonials` ou um tipo de conteúdo próprio).
- Refazer as 30+ páginas de destino num **modelo único** de página.
- Fazer tudo num ambiente de teste (staging) antes de publicar.

## Decisões em aberto

- Quem tem acesso ao painel/hospedagem para aplicar as etapas (proprietária, Agência MKP, Julio)?
- Etapa 2: tema pronto (Kadence/GeneratePress) ou tema próprio?
