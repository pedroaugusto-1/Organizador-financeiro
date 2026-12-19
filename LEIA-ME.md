# Organizador Financeiro — primeira versão PWA

## O que foi preparado
- `index.html`: aplicativo original preparado para instalação como PWA.
- `manifest.json`: nome, ícones, cores e modo de exibição do aplicativo.
- `service-worker.js`: cache do aplicativo para abertura offline após a primeira visita.
- `icons/`: ícones PWA de 192px e 512px.

## Como testar
1. Extraia todos os arquivos mantendo a estrutura das pastas.
2. Publique a pasta em um host HTTPS (por exemplo, GitHub Pages).
3. Abra o endereço publicado no Chrome ou Edge.
4. Use o botão **Instalar aplicativo**, quando disponível, ou o menu do navegador.

Não teste abrindo `index.html` diretamente com `file://`: Service Workers exigem localhost ou HTTPS.

## Limitação desta etapa
Os dados continuam salvos no `localStorage` do navegador. Ainda não há cadastro, login, sincronização em nuvem ou recuperação de conta. Não use esta versão como armazenamento único de informações importantes: mantenha backups exportados pelo próprio aplicativo.
