# Inclusa Vision

Acessibilidade no transporte público para pessoas com deficiência visual. Site e demonstração publicados em [inclusavision.com.br](https://inclusavision.com.br), sem login.

![Página inicial do Inclusa Vision](docs/screenshots/inicio.png)

## O problema

Quem não enxerga o ônibus depende de outras pessoas para saber qual linha está chegando, onde embarcar e onde descer. Painel e letreiro são informação visual. O Inclusa Vision coloca essa informação em voz: o celular percebe o ônibus chegando, fala qual linha é, acompanha a viagem parada a parada e avisa a hora de descer.

## Demonstração que funciona hoje

Na seção Experimente a ideia do site, dentro de um celular no desktop e em tela cheia no mobile:

![Demonstração dentro do celular no desktop](docs/screenshots/demonstracao-celular.png)

- Autocomplete real de origem e destino com lugares do OpenStreetMap, via Photon, com teclado e listbox acessível.
- Destino falado ou digitado por cidade, por exemplo rodoviária de São Paulo, com opções reais como Tietê, Barra Funda e Jabaquara. Simular sem escolher sugestão leva à rodoviária principal da cidade.
- Botão de localização com a posição real do navegador, cidade e bairro no campo, margem de precisão mostrada quando a leitura é aproximada.
- Rota com trecho a pé pontilhado até o embarque e trajeto viário pelo OSRM, mapa Leaflet e OpenStreetMap.
- Favoritos de um toque, passo a passo da viagem e simulação com voz em português em fila, cada aviso termina antes do próximo começar.
- Ações com hierarquia clara e ícone com rótulo: Buscar rota em destaque mostra o caminho no mapa, Falar destino ouve a cidade e Simular viagem reproduz os avisos por voz, com estado de ouvindo e botão de parar a simulação.

![Mapa com rota na demonstração](docs/screenshots/mapa-rota.png)

Linha e horário do ônibus na demonstração são estimativa rotulada, não dado real de transporte. Lugares e trajeto são reais.

| Desktop | Mobile |
| --- | --- |
| ![Demonstração no desktop](docs/screenshots/demonstracao-celular.png) | ![Demonstração no mobile](docs/screenshots/mobile-demonstracao.png) |

## Estado do projeto, sem exagero

| Parte | Estado |
| --- | --- |
| Site e demonstração com mapa, busca, voz e localização | Pronto e publicado |
| API Node.js, Express, MySQL e JWT, com testes automatizados e CI | Pronto, em [inclusa-vision-api](https://github.com/pedr0coder/inclusa-vision-api) |
| Aplicativo Flutter | Protótipo, em [Inclusa-Vision-APP](https://github.com/pedr0coder/Inclusa-Vision-APP) |
| Detecção do ônibus por radiofrequência | Visão futura, ainda não construída |
| Validação com usuários com deficiência visual | Próximo passo, ainda não feita |

## Stack

React 19, Vite 8, Tailwind CSS 4, Leaflet, Framer Motion e Lucide React. Busca de lugares com Photon, rotas com OSRM e mapa OpenStreetMap, todos gratuitos e sem chave. Deploy no GitHub Pages via GitHub Actions a cada push na main.

Acessibilidade do site: alto contraste, foco visível, skip link, aria-live nos avisos da demonstração, áreas de toque de 44px e prefers-reduced-motion respeitado nas animações.

## Como rodar

```bash
npm install
npm run dev
npm run lint
npm run build
```

## Links

- Site: https://inclusavision.com.br
- Aplicativo: https://github.com/pedr0coder/Inclusa-Vision-APP
- API: https://github.com/pedr0coder/inclusa-vision-api
- Autor: Pedro Cortez Missão, https://github.com/pedr0coder
