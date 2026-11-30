# Snapshot publicado — Tempus Decor v1.0.0

Arquivo de referência da versão aprovada no Worker `tempus-decor-preview`.

- Worker publicado: versão 49, de 24/11/2026.
- Arquivo: `site.tar.gz` contém os 2.304 arquivos servidos pelo Worker (221.220.981 bytes descompactados).
- `MANIFEST.json` registra caminho, tamanho e SHA-256 de cada arquivo do snapshot original.
- A comparação do `index.html`, bundles JS/CSS principais e banner da Home com a URL publicada resultou em hashes idênticos.
- O snapshot foi gerado do diretório `deploy-cloudflare/site` e inclui a cópia estática WordPress que serviu a publicação. Ele é uma referência histórica e não substitui o app React/Vite da raiz.
- Para extrair: `tar -xzf site.tar.gz -C <diretório-de-destino>`.

Esta baseline representa o estado publicado em 24/11/2026. A captura foi arquivada em 30/11/2026. Não representa um novo deploy nem uma tag Cloudflare.
