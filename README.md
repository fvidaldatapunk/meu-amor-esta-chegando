# Meu amor está chegando

Site para acompanhar o voo de quem você ama, como se você estivesse na torre de controle.
É um único arquivo (`index.html`), sem build e sem servidor, pronto para o GitHub Pages.

## O que ele faz

- Você informa o nome do seu amor, o número do voo, os aeroportos e os horários de decolagem e pouso.
- Mostra contagem regressiva até o abraço, status do voo, altitude, velocidade e distância.
- Mapa com a rota e o avião se movendo. A posição é estimada pela rota e pelos horários.
- Posição real opcional: informe o código ICAO24 do avião e o mapa usa os dados da OpenSky Network.
- Compartilhar: link, WhatsApp, menu de compartilhar do celular e cartão de embarque em PDF.
- "Marcar onde te espero" coloca no mapa o ponto onde você está, e esse ponto vai junto no link e no PDF.

Os dados do voo ficam dentro do próprio link (depois do `#`). Nada é guardado em servidor.

## Como publicar no GitHub Pages

1. Crie um repositório chamado `meu-amor-esta-chegando` e envie estes arquivos.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em um ou dois minutos o site fica em `https://SEU-USUARIO.github.io/meu-amor-esta-chegando/`.

## Como personalizar

- **Mais aeroportos:** no `index.html`, procure `const RAW=` e acrescente uma linha no formato
  `CÓDIGO|Cidade|Nome do aeroporto|latitude|longitude|FUSO`. As siglas de fuso (`SP`, `MD`, `NY`...) estão na tabela `TZ` logo acima.
- **Cores:** variáveis no começo do CSS (`--magenta`, `--violet`, `--rose`).
- **Textos da torre de controle:** lista `msgs` dentro da função `render`.

## Limites que vale conhecer

- Sem o código ICAO24, a posição do avião é uma estimativa. Para a posição oficial, o botão
  "Abrir no Flightradar24" leva ao voo em tempo real.
- A OpenSky gratuita limita as consultas por dia. O site consulta a cada 2 minutos, só perto do horário do voo.
- O mapa já vem com um mapa-múndi embutido, que não depende de nenhum serviço externo.
  O botão "Mapa detalhado" liga ruas e cidades (CARTO/OpenStreetMap). Se esse serviço exigir chave ou falhar, o site volta sozinho ao mapa simples.
  Para usar um serviço com chave (MapTiler, Stadia etc.), troque `TILE_URL` e `TILE_OPTS` no começo do script.
- As bibliotecas Leaflet e jsPDF vêm de CDN, então a primeira abertura precisa de internet.
