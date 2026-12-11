# LeFe Home V27.0.6 — Pôster oficial e enquadramento do login

## O que mudou
- A tela de abertura usa o pôster vertical escolhido, preservando a composição, os textos e os ícones da arte original.
- O pôster completo é exibido sem corte. Em telas com proporção diferente, um fundo ampliado e desfocado preenche o restante da tela sem cortar a arte principal.
- A barra fixa de 72% da imagem foi removida apenas de sua área, para receber uma barra dinâmica na mesma posição.
- Tempo mínimo de abertura aumentado para aproximadamente 6,5 segundos, com progresso gradual e transição suave.
- A ilustração do login foi reenquadrada em 16:9, com espaço lateral ao redor do casal e `object-fit: contain`, para evitar cortes de cabelo, rosto e ombros.
- Cache/PWA atualizado para V27.0.6.

## Instalação
Substitua no GitHub os arquivos `index.html`, `style.css`, `app.js`, `service-worker.js` e `manifest.json`, além dos novos arquivos:
- `assets/lefe-home-splash-v27-0-6.webp`
- `assets/casal-login-v27-0-6.webp`

Não há alterações no Google Apps Script, na planilha, nas credenciais ou nas funcionalidades dos módulos.
