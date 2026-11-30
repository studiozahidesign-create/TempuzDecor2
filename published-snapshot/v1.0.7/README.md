# Snapshot publicado — Tempus Decor v1.0.7

Atualização incremental da aba Camas na quarta seção da Home no Worker `tempus-decor-preview`.

- Worker Version ID: `54342a53-3c80-4be9-b22f-28aa06fac54e` (ativo em 30/11/2026; tag Cloudflare `v1.0.7`).
- A aba `Camas` usa `banner-camas-tab.jpg`; as outras categorias mantêm suas imagens atuais.
- O hero do topo continua com `banner-principal.jpg`; a segunda dobra continua com `banner-segunda-dobra.jpg`.
- `MANIFEST.json` lista os 2.306 arquivos e seus hashes SHA-256.
- `site-patch.tar.gz` contém o bundle atualizado e a imagem otimizada; SHA-256: `7a9440b16ab03cd0247a27cd2a80c2e38e2bcbb63fa7b09c79e07b159f59c76a`.
- PNG original fornecido: 2.289.407 bytes; SHA-256 `dd02747d8851b62cfb578aab6047f54594c007eedb0f92684bf08e5a4f824760`.

Para reconstruir a versão: extraia `../v1.0.4/site.tar.gz` e aplique, em ordem, `../v1.0.5/site-patch.tar.gz`, `../v1.0.6/site-patch.tar.gz` e este `site-patch.tar.gz` sobre a mesma pasta.