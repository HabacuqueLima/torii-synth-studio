# Torii Synth Studio

Site-jogo do acervo do Torii Synth Studio, em São Paulo. A pessoa gira o rolo de fita, a luz corre pelas 69 máquinas em pixel art e para em uma delas. A cartela mostra os dados, toca ao passar o dedo e leva ao pedido de diária.

Site: https://habacuquelima.github.io/torii-synth-studio/

## Arquivos

- `index.html`: o site inteiro (textos, desenhos e sons)
- `capa.png`: imagem que aparece ao compartilhar o link
- `favicon.svg` e `icone-180.png`: ícones

Não há instalação nem etapa de build. Para testar, abra `index.html` no navegador.

## Onde mexer

- **Máquinas:** lista `const S=[` no `index.html`. Cada linha traz nome curto, nome, ano, origem, vozes, tipo, frase, sons, quem usou, tipo de som e desenho.
- **Frases das máquinas:** escondidas. Troque `FRASES=false` por `FRASES=true` para mostrar.
- **Contato:** procure por `toriisynthstudio`.

## Pendências

- Revisar anos, vozes e artistas com o estúdio
- Trocar os sons provisórios por gravações do acervo
- Trocar o logo traçado pelo arquivo original

Os nomes e marcas dos instrumentos pertencem aos seus donos. Os desenhos são interpretações em pixel art.
