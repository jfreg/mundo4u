# Mundo4U — modernização do site

Projeto de modernização do site **mundo4u.com.br** (agência de intercâmbio, WordPress).

## Objetivos

1. **Velocidade**: é a principal reclamação. A home hoje baixa ~9 MB em 115 arquivos.
2. **Visual moderno**, sem alterar o conteúdo por enquanto.
3. **Manter o WordPress**: a proprietária atualiza o site pelo painel (wp-admin), e isso deve continuar.

## Estrutura

| Pasta / arquivo | O que é |
|---|---|
| `prototipo/index.html` | Proposta visual da nova home: HTML puro, abre direto no navegador |
| `docs/diagnostico-velocidade.md` | Medição da home atual e a lista do que pesa |
| `docs/plano.md` | Plano em duas etapas (ganho rápido + novo tema) |
| `CLAUDE.md` | Contexto do projeto para o Claude no VS Code |

## Ver o protótipo

- **Local**: abra `prototipo/index.html` no navegador.
- **Online (para apresentar)**: com o GitHub Pages ativado, fica em
  `https://<seu-usuario>.github.io/mundo4u/prototipo/`

As fotos e o logo aparecem como espaços reservados com o nome do arquivo original.
Para usar as imagens reais, coloque-as em `prototipo/img/` e troque os espaços reservados.

## Status

- [x] Diagnóstico de velocidade da home
- [x] Protótipo da nova home (desktop, adapta ao celular)
- [ ] Imagens reais no protótipo
- [ ] Aprovação do visual pela proprietária
- [ ] Etapa 1: ganho rápido de velocidade no site atual
- [ ] Modelos das páginas internas (destino, universidade, formulário)
- [ ] Etapa 2: novo tema leve no WordPress
