# Chances no Brasileirão

Probabilidades de cada time no Campeonato Brasileiro (Séries A e B), atualizadas rodada a rodada: chance de título, de Libertadores ou acesso, de rebaixamento e de terminar em cada posição.

**Acesse o site:** https://thiagnascsilva.github.io/Campeonato-Brasileiro/

## O que o site mostra

- **Tabela principal:** a classificação com a pontuação projetada e as chances de título, de G6 (Série A) ou de acesso (Série B) e de rebaixamento, para cada time.
- **Probabilidade de terminar em cada posição:** um mapa de calor do 1º ao 20º lugar.
- **Histórico:** dá para voltar a qualquer momento do campeonato, do Pré-Campeonato até a última rodada, e ver como as chances mudaram.
- **Jogos da rodada:** os resultados que entraram no cálculo.

## Como as probabilidades são calculadas

A força de cada time é medida por um rating Elo próprio, que começa a temporada a partir do rating final da anterior. A partir dos ratings, o campeonato que falta é simulado 1 milhão de vezes, jogo a jogo e com placar, para aplicar os critérios de desempate. A probabilidade de cada resultado é a fração das simulações em que ele acontece. Os jogos já disputados entram com o resultado real.

A explicação completa está na página [Como funciona o modelo](https://thiagnascsilva.github.io/Campeonato-Brasileiro/metodologia.html).

## Sobre este repositório

Este repositório contém só o site já gerado, na pasta [`docs/`](docs/), publicado pelo GitHub Pages. As páginas são HTML estático, com os dados das simulações embutidos. O modelo e as simulações rodam fora daqui, e a cada rodada as páginas são geradas de novo e publicadas.

## Autor e contato

Feito por **Thiago Nascimento da Silva**, doutor em Lógica. Disponível para projetos de análise de dados e modelagem estatística.

- E-mail: [tns.dados@gmail.com](mailto:tns.dados@gmail.com)
- LinkedIn: [linkedin.com/in/thiagnascsilva](https://www.linkedin.com/in/thiagnascsilva/)
