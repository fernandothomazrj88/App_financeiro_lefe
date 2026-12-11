# LeFe Home V27.0.4 — Tela de abertura

## O que mudou
- Adicionada uma tela de abertura antes do login (ou da home, quando já existe sessão salva).
- A arte do casal e dos módulos fica em `assets/lefe-home-splash.webp`.
- A barra de progresso substitui a porcentagem estática que fazia parte da arte.
- A tela aguarda a imagem e a preparação da interface; depois faz uma transição suave para o acesso.
- Service Worker atualizado para `lefe-home-v27-0-4` e com a nova arte no pré-cache.

## Instalação
Substitua no GitHub os arquivos `index.html`, `app.js`, `style.css`, `manifest.json`, `service-worker.js` e a pasta `assets/` (incluindo `lefe-home-splash.webp`).

Não há alterações no Apps Script, na API, nas planilhas ou na estrutura dos módulos.

Depois de publicar, feche e abra novamente o PWA. Caso a versão antiga continue aparecendo, atualize a página uma vez para concluir a atualização do cache.
