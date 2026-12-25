# Enxágue

Site de lava-rápido em que a pessoa limpa a espuma do carro com o mouse ou com o dedo e depois agenda a lavagem.

O Enxágue é uma marca fictícia. Os valores e horários são de exemplo, e nada é enviado nem guardado.

**[Limpar o carro](https://gwcodes.com.br/lavagem/)**

![Tela coberta de espuma, com parte do carro aparecendo](docs/espuma.jpg)

## O que dá para fazer

- Passar a mão na espuma até o carro aparecer, ou enxaguar tudo com um botão.
- Escolher o tamanho do veículo, o tipo de lavagem, o dia e a hora.
- Ver o valor mudar conforme a escolha e receber um resumo no final.

![Carro vermelho limpo, com o botão para escolher a lavagem](docs/carro.jpg)

## Como funciona

HTML, CSS e JavaScript, sem bibliotecas.

- `assets/espuma.js`: a espuma e o jeito que ela sai.
- `lavagem.js`: o agendamento.

## Como rodar

```bash
git clone https://github.com/GWCodesDev/lava-rapido-enxague.git
cd lava-rapido-enxague
python -m http.server 8000
```

Abra http://localhost:8000. Precisa de internet para carregar as fotos.

As fotos são do Unsplash, com os autores em `creditos.html`. As fontes Archivo e Instrument Serif têm a licença junto dos arquivos.

Este projeto também está dentro do meu [portfólio](https://gwcodes.com.br).

## Autor

Gabriel William · [Portfólio](https://gwcodes.com.br) · [LinkedIn](https://www.linkedin.com/in/gabriel-william7/)
