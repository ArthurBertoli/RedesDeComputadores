# Redes 5G privadas para IIoT e comparação com LoRaWAN

Trabalho da disciplina de **Redes de Computadores** (Udesc), feito por Arthur B. Silva, André V. Trentini, Herton S. e Silva e Mariana dos Santos.

O trabalho compara, por simulação no **OMNeT++**, uma rede **5G privada** (Simu5G + INET) e uma rede **LoRaWAN** (FLoRa + INET) no chão de fábrica e na logística interna de uma indústria (IIoT). O cenário é uma planta padronizada de 1 km². As simulações variam a densidade de sensores e o intervalo de envio.

## Métricas avaliadas

Latência, vazão útil, alcance e cobertura em canal industrial, confiabilidade (taxa de entrega) e consumo de energia.

## Principais resultados

| Métrica | 5G privado | LoRaWAN (um gateway) |
|---|---|---|
| Taxa de entrega | 100% em todos os cenários | 45% a 62% |
| Latência média | 8,5 a 9,0 ms | 132 a 858 ms (estimada) |
| Consumo do rádio | 26 a 38 mW | 0,3 a 2,2 mW |
| Pilha AA de lítio | menos de 2 semanas | até 3,1 anos (envio a cada 300 s) |

- No 5G, o HARQ corrige os raros erros da primeira transmissão (0,07% a 0,21%).
- No LoRaWAN, a maior parte das perdas (81% a 99,6%) vem de sinal abaixo da sensibilidade do receptor, e não de colisões.
- O tempo no ar limita o LoRaWAN. Em SF12, um quadro de 45 bytes leva 2,1 s, e o limite de 1% de ocupação da banda EU868 permite só um envio a cada 3,6 minutos.

**Conclusão:** nenhuma das duas redes atende sozinha à fábrica.

- O 5G privado serve para robôs móveis, AGVs e monitoramento de alta taxa, desde que haja alimentação contínua.
- O LoRaWAN serve para sensores a bateria com envio esparso.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Trabalho___Redes.pdf` | artigo completo, com fundamentação, manual de instalação, manual de uso e resultados |
| `5G Privado vs LoRaWAN para IIoT — Apresentação.pdf` | slides da apresentação |
| `Guia de instalação OMNeT++ no Windows (LoRaWAN e 5G).pdf` | passo a passo para instalar o OMNeT++, o INET, o Simu5G e o FLoRa no Windows |
