# Jest — fuso horário não se troca dentro do teste

Aprendizado da atividade cloudpark-erp#813 (fotos da visita).

**Status:** confirmado. Reproduzido e corrigido, com o teste passando em UTC e em São Paulo.

## O que aconteceu
Um teste trocava `process.env.TZ` para `America/Sao_Paulo` no meio da execução, para checar o nome de arquivo com hora local. Isolado, o teste passava. Na suíte completa, falhava: o worker do Jest já tinha outro fuso, e a troca em runtime não era aplicada ao `Date`.

## Regra
- Não mudar `process.env.TZ` dentro de um teste. O resultado depende da ordem em que os arquivos rodam.
- Montar o valor esperado com os getters locais do próprio `Date` fixado (`getFullYear`, `getMonth`, `getDate`, `getHours`, `getMinutes`, `getSeconds`), com padding de 2 dígitos, espelhando o formato do código.
- Rodar o teste com `TZ=UTC` e com `TZ=America/Sao_Paulo` para provar que ele não depende do fuso.
