# Tempus Decor v1.0.1 — banner da Home

- Banner escolhido: `banner-principal-original.png` (original enviado pelo usuário).
- Arquivo otimizado servido pela Home: `banner-principal.jpg` (1672 × 941, JPEG qualidade 92).
- Worker: `worker.js.txt`; intercepta somente `/wp-content/themes/tempus-decor/dist/images/home/banner-principal.jpg` e busca o JPEG versionado via Git LFS neste repositório.
- A configuração `run_worker_first` inclui somente essa rota nova além das quatro rotas de API já existentes. Os assets estáticos da versão 1.0.0 são mantidos.
- `MANIFEST.json` registra tamanho e SHA-256 dos dois arquivos de imagem e do Worker.

