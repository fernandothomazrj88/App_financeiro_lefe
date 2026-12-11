# LeFe Home V27.0.4

## Novidades desta versão
- Tela de abertura ilustrada antes do login ou da home com sessão salva.
- Barra de carregamento dinâmica, sincronizada com a preparação da interface e o carregamento da arte.
- Nova arte otimizada em `assets/lefe-home-splash.webp` e adicionada ao pré-cache do PWA.

## Módulo **🛍️ Compras Planejadas**

Serve para guardar compras futuras sem exigir data de compra.

### Recursos
- Adicionar pelo link do produto
- Tentar buscar automaticamente nome, descrição, preço, loja e imagem
- Preenchimento manual quando a loja não permite leitura automática
- Categorias
- Status: Quero comprar, Pesquisando, Aguardando, Comprada, Desistimos
- Total planejado
- Abrir o produto original

## Backend
No Apps Script, criar um arquivo chamado `ComprasPlanejadasApi.gs` com o conteúdo deste projeto e executar uma vez:

`configurarModuloComprasPlanejadas`

Depois substituir o `Api.gs` pela versão V16 fornecida no pacote.

## Frontend
Enviar para o GitHub os arquivos do frontend, principalmente:
- index.html
- app.js
- style.css
- service-worker.js
- manifest.json
- assets/

Não colocar arquivos `.gs` no GitHub.

## Observação sobre links
A busca automática depende dos metadados que a loja disponibiliza e pode ser bloqueada por algumas lojas. Quando isso acontecer, o formulário continua permitindo preencher os dados manualmente.

## Atualização V27.0.5
Abertura responsiva em tela cheia, imagem do casal reenquadrada em 16:9 e carregamento com duração mínima de aproximadamente 4,2 segundos. Consulte `README-V27.0.5.md`.
