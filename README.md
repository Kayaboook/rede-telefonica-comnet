# Rede telefónica de cinco cidades: dimensionamento e simulação

Quantos circuitos são precisos para que menos de 1 em cada 100 chamadas encontre a linha ocupada? Este projeto responde a essa pergunta para uma rede telefónica com cinco cidades do Benim: primeiro com contas de teoria do tráfego, depois com uma simulação de 8 horas no COMNET III.

**Resultado:** em 71 485 tentativas de chamada, o bloqueio global foi de 0,3 %. O pior dos 42 fluxos ficou em 0,8 %, abaixo do limite de 1 %.

![Topologia da rede no COMNET III](imagens/topologia.png)

## A rede

| Central | Local | Habitantes | Subscritores (47 %) |
|---|---|---:|---:|
| A | Porto-Novo | 130 000 | 61 100 |
| B | Abomey-Calavi | 95 000 | 44 650 |
| C | Cotonou | 180 000 | 84 600 |
| D | Ouidah | 55 000 | 25 850 |
| E | Grand-Popo | 28 000 | 13 160 |

Há mais duas centrais ligadas a Cotonou: **HOSP**, a central privada de um hospital com 100 números, e **OUT**, a saída para o resto do país. Quase tudo passa por Cotonou; só A e B têm também uma ligação direta entre si. Nenhuma chamada faz mais de dois saltos.

## Como foi feito

1. **Tráfego de cada fluxo.** Cada subscritor faz em média 0,03 chamadas por hora para fora da sua localidade, com 159 s de duração. O tráfego em Erlang é a taxa de chamadas vezes a duração, em horas.
2. **Tráfego de cada ligação.** Somam-se todos os fluxos que passam por ela, nos dois sentidos. Uma chamada de D para E conta em C–D e em C–E.
3. **Número de circuitos.** A fórmula de Erlang B dá o mínimo para um bloqueio inferior a 1 %, ligação a ligação.
4. **Simulação e ajuste.** O mínimo teórico olha para cada ligação sozinha, mas muitas chamadas atravessam duas. Por isso, aumentaram-se os circuitos em seis das sete ligações até todos os fluxos cumprirem o limite.

Na ligação A–B, toda a capacidade foi reservada para chamadas diretas, e uma classe de encaminhamento limita a dois saltos as chamadas com origem nas cinco cidades.

![Fluxos de tráfego em cada ligação](imagens/fluxos.png)

## Circuitos

| Ligação | Tráfego (Erlang) | Ponto de partida | Configuração final |
|---|---:|---:|---:|
| A–B | 28,33 | 40 | 40 |
| B–C | 94,95 | 115 | 120 |
| A–C | 133,59 | 155 | 165 |
| C–D | 74,08 | 90 | 93 |
| C–E | 38,51 | 50 | 60 |
| C–OUT | 183,29 | 205 | 213 |
| C–HOSP | 4,08 | 10 | 20 |
| **Total** | | **665** | **711** |

> **Nota:** o relatório refere em alguns pontos 50 circuitos em A–B e um total de 721. A folha de cálculo e as capturas do simulador mostram 40, o que dá 711. São esses os valores desta tabela.

## Resultados

| Origem | Chamadas | Bloqueio | Média de saltos |
|---|---:|---:|---:|
| A | 14 449 | 0,3 % | 1,5 |
| B | 10 615 | 0,2 % | 1,5 |
| C | 20 492 | 0,2 % | 1,0 |
| D | 6 045 | 0,4 % | 1,7 |
| E | 3 125 | 0,4 % | 1,7 |
| HOSP | 32 | 0,0 % | 1,7 |
| OUT | 16 727 | 0,4 % | 1,6 |
| **Total** | **71 485** | **0,3 %** | **1,4** |

O hospital só fez 32 chamadas, por isso o seu 0,0 % diz pouco sobre o bloqueio a longo prazo.

A ligação mais carregada é a que sai para o resto do país, com cerca de 182 circuitos ocupados em média:

![Ocupação da ligação C–OUT ao longo da simulação](imagens/ocupacao-c-out.png)

## O que há aqui

| Pasta | Conteúdo |
|---|---|
| [`simulacao/`](simulacao) | Modelo da rede, para abrir no COMNET III (`.c3`) |
| [`dimensionamento/`](dimensionamento) | Folha de cálculo com os 42 fluxos, a matriz de encaminhamento e os circuitos |
| [`relatorio/`](relatorio/relatorio.pdf) | Relatório completo, com a configuração passo a passo e as probabilidades de Poisson |
| [`docs/enunciado.md`](docs/enunciado.md) | Resumo do que era pedido e enunciado original |

## Contexto

Projeto 1 de Redes com Integração de Serviços, da Licenciatura em Engenharia Eletrotécnica e das Telecomunicações da Escola Superior de Tecnologia de Castelo Branco, 2026/2027. Docente: Hugo Marques.

Autor: Echarme Kaya.
