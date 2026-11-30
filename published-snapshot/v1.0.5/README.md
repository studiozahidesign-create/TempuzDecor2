# Snapshot publicado — Tempus Decor v1.0.5

Correção incremental do snapshot v1.0.4, sincronizada ao Worker `tempus-decor-preview`.

- Worker Version ID: `52f21c40-2a25-4e7f-beda-8c1b1dc0d6ac` (ativo em 30/11/2026; tag Cloudflare `v1.0.5`).
- Corrige o elemento `editorial-hero-image` da Home para usar `/images/home/banner-principal.jpg` no topo. As imagens das outras seções continuam com seus próprios placeholders.
- `MANIFEST.json` contém hashes de todos os 2.304 arquivos da versão ativa.
- `site-patch.tar.gz` contém somente o bundle da Home alterado; SHA-256: `82ca1fe015be27cd8fd2f45d27234fa0ca0fb35181b631825eb76eac8d05c853`.
- Os hashes do HTML, manifesto Vite, bundle da Home e imagem foram comparados com o Worker ativo.

Para reconstruir a versão: extraia `../v1.0.4/site.tar.gz` e, sobre a mesma pasta, extraia `site-patch.tar.gz`.