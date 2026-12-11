# LeFe Home V27.0.5 — Abertura responsiva

## O que mudou
- A tela de abertura agora ocupa toda a área visível do navegador/PWA, inclusive em dispositivos móveis.
- A imagem do casal foi ajustada para uma composição horizontal 16:9, sem borda cortada ou rostos fora do enquadramento.
- O layout da abertura foi dividido em elementos responsivos: marca, imagem, recursos, barra de progresso e versículo.
- O tempo mínimo de exibição passou para aproximadamente 4,2 segundos.
- O progresso avança gradualmente durante a preparação e termina somente depois do carregamento da imagem e do tempo mínimo.
- O cache do PWA foi atualizado para V27.0.5.

## Instalação
Substitua no GitHub os arquivos `index.html`, `style.css`, `app.js`, `service-worker.js` e `manifest.json`, além de adicionar `assets/lefe-home-casal.webp`.

Não há alterações no Google Apps Script, na planilha, no login ou nos módulos funcionais.

Depois de publicar, feche e abra novamente o PWA. Se o dispositivo mantiver uma versão antiga, feche todas as janelas do app e abra-o novamente para concluir a atualização do Service Worker.
