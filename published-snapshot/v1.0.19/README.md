# v1.0.19 — corrige montagem duplicada da Home

Data: 2026-11-30
Worker: `tempus-decor-preview`
ID da versão Cloudflare ativa: `5840ad5f-7805-4f79-b1a4-96fa48a46664`

Corrige a Home duplicada ao fazer os chunks da Home, rodapé e catálogo compartilharem o mesmo bundle React. O HTML tem um único ponto de montagem. A sombra escura, os textos claros e as imagens dos quatro slides foram preservados.

- `main-HomeStory019.js`, `HomePage-HomeStory019.js`, `SiteFooter-HomeStory019.js` e `productCatalog-HomeStory019.js`: módulos ativos usando um único bundle.
- `index.html` e `vite-manifest.json`: entrada e referências dos módulos.
- `banner-tempo-do-descanso-noite.jpg`: banner 04/04 preservado; SHA-256: `1b771c9a0c71b0f5029693f1a53eb45d94f71d6dab614d3364fa6e25580a2e14`.
- `MANIFEST.json`: manifesto da árvore implantada (2323 arquivos, 225369161 bytes); SHA-256: `39ef7bf97375579a5cacaf16601d30bb5787ef1701e127e78b1dd8629eeb5e9f`.
- Solicitante: usuário do projeto Tempus Decor.