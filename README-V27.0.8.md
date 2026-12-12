# LeFe Home V27.0.8 — Splash Mobile Fullscreen

## Ajuste
- O pôster original de carregamento agora ocupa toda a área útil da viewport mobile.
- Removidas as faixas pretas superior e inferior causadas pelo contêiner limitado à proporção 2:3.
- A arte do pôster é mantida integralmente, sem `cover`/recorte.
- A imagem de login e os demais módulos permanecem iguais à V27.0.7.

## Arquivos alterados
- `style.css`: `.splash-poster` ocupa `inset: 0`; imagem usa `object-fit: fill`.
- `index.html`: atualização dos parâmetros de cache.
- `service-worker.js`: cache atualizado para V27.0.8.

Não há alterações no Apps Script, autenticação, planilhas ou módulos.
