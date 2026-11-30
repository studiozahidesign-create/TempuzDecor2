# Tempus Decor v1.0.1 — banner da Home

- Banner escolhido: `banner-principal-original.png` (original enviado pelo usuário).
- Arquivo otimizado servido pela Home: `banner-principal.jpg` (1672 × 941, JPEG qualidade 92).
- Worker: `worker.js.txt`; a rota do banner delega ao binding de assets da própria versão publicada. O manifesto estático recebe o novo JPEG no caminho original.
- A configuração `run_worker_first` inclui essa rota além das quatro rotas de API já existentes. O novo manifesto preserva todos os demais assets estáticos.
- `MANIFEST.json` registra tamanho e SHA-256 dos dois arquivos de imagem e do Worker.


