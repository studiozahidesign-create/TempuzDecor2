# v1.0.16 — correção dos bundles da Home

Data: 2026-11-30
Worker: `tempus-decor-preview`
ID da versão Cloudflare ativa: `09183220-0684-4dcb-8933-1cc6108c56a1`

Corrige a referência do chunk da Home para compartilhar o mesmo bundle principal e a mesma instância React, removendo o erro de renderização #321. Mantém o banner aprovado no slide 04/04 e os demais banners.

- `main-HomeStory015.js`, `HomePage-HomeStory015.js`, `index.html` e `vite-manifest.json`: arquivos ativos com referências corrigidas.
- `banner-tempo-do-descanso.jpg`: imagem ativa; SHA-256: `545431b5a81f3b2f1c6b6b0326b3c9598e7fe279e1f1309288c6de08325b12f4`.
- `banner-tempo-do-descanso-original.png`: imagem recebida; SHA-256: `bd4056b25609bab0d0f67da8187db3ccf040a2977d3164325a91d25ffd86e116`.
- `MANIFEST.json`: manifesto integral da árvore implantada (`2315` arquivos, `224115784` bytes); SHA-256: `dbbe73d33b4361d297241a4d2222d729f39cd6d08908d3c9937f5b78e11ae6a4`.
- Solicitante: usuário do projeto Tempus Decor (correção após captura do erro).
