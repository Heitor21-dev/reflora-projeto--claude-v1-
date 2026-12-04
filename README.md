# ReFlora — site (protótipo)

Plataforma de mapeamento de áreas desmatadas e recomendação de espécies. **Os dados do mapa, da análise e as ilustrações são fictícios.**

## Estrutura
```
reflora-projeto/
├── index.html        marcação de todas as seções
├── css/style.css     estilos (12 blocos comentados)
├── js/
│   ├── utils.js      atalhos globais ($, RN, rmo)
│   ├── home.js       tela inicial: efeitos, contadores, revelação
│   ├── steps.js      sete passos e faixa de progresso
│   ├── map.js        mapa simulado, seleção do ponto, painel lateral
│   ├── analysis.js   consulta, resultado, espécies e ilustrações
│   ├── assistant.js  chat ReFlora IA e leitura por voz
│   └── a11y.js       painel de acessibilidade e atalhos
└── assets/           hero.jpg (foto da tela inicial) e logo.png
```
Os scripts precisam ser carregados nesta ordem (já está no `index.html`).

## Executar
Abra `index.html` no navegador; não precisa instalar nada. Só as fontes (Inter e Bricolage Grotesque) vêm do Google Fonts; sem internet o site usa fontes do sistema.

## Atalhos
Alt+C chat · Alt+A acessibilidade · Esc fecha painéis.

## APIs integradas (v2)
- **Leaflet + OpenStreetMap**: mapa interativo (CDN cdnjs). Busca por endereço via Nominatim; por CEP via ViaCEP + Nominatim.
- **Flora e Funga do Brasil (JBRJ)**: `https://servicos.jbrj.gov.br/v2/flora/taxon/{Gênero espécie}` valida nome, família e domínio de cada espécie.
- **Herbário Virtual Reflora**: link por espécie (consulta de registros de espécimes).
- **MapBiomas**: link para a plataforma. Para exibir a camada no mapa, preencha `MAPBIOMAS_TILE_URL` em `js/map.js` com um modelo XYZ `{z}/{x}/{y}`; a quantificação de área exige servidor próprio ou Earth Engine.
- **Fotos**: miniaturas dos artigos das espécies na Wikipédia (arquivos do Wikimedia Commons, cada um com sua licença); sem foto, o site usa a ilustração.
Requer internet. Se alguma API falhar, o site mostra aviso e segue funcionando.
