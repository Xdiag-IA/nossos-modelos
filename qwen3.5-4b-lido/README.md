---
license: apache-2.0
base_model: Qwen/Qwen3.5-4B
library_name: peft
language:
- pt
tags:
- peft
- lora
- medical
- portuguese
---

# Qwen3.5 4B lido (Papagaio)

**Conhecimento dos protocolos clínicos do SUS em português.** O Qwen3.5 4B depois de ler os protocolos clínicos e diretrizes terapêuticas do Ministério da Saúde (pacote A). Responde melhor perguntas sobre esses protocolos, abertas ou de verdadeiro ou falso.

> Esta é a versão **anterior** à que usamos. A regra do projeto é usar a melhor versão e publicar a anterior.
> A versão em uso hoje é a **S5-nano lido**. Resultado dela: verdadeiro ou falso 71,2% (origem 65,6%); perguntas abertas 68,5% (origem 39,3%).

## O que faz

- **Entrada:** uma pergunta em português.
- **Saída:** a resposta em texto.
- **Modelo-base:** [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B), licença Apache 2.0.

## Como foi treinado

- **Nesta versão:** leitura contínua dos 17.279 textos do pacote A (62,5 milhões de tokens), LoRA rank 48 em todas as camadas lineares, janelas de 1.024 tokens, uma passada, numa RTX 3080 Ti a 180 W.
- **Dados:** 17.279 textos públicos do pacote A (62,5 milhões de tokens): PCDT e protocolos do SUS.
- **Cuidado contra atalho:** a prova usa a divisão de teste da PCDT-QA, que o modelo não leu; o juiz das perguntas abertas é o Opus 5.5.

## Resultado desta versão

verdadeiro ou falso 68,1% (origem 59,8%); perguntas abertas 61,4% (origem 22%). (Estudos E23, E28 do projeto.)

## Limites

- a leitura piorou a anamnese do mesmo modelo (70,5 contra 77,5, E29).
- nas perguntas abertas, o S5-nano lido o passou (68,5% contra 61,4%).
- Modelo de pesquisa. Não substitui o exame nem o laudo do médico.

## O que não vai junto

Só o adaptador e este cartão. Nenhuma tela, laudo ou dado de paciente é publicado.

## Versões

| Versão | Data | Situação | Resultado |
|---|---|---|---|
| Qwen3.5 4B lido | 2026-12-05 | anterior | verdadeiro ou falso 68,1% (origem 59,8%); perguntas abertas 61,4% (origem 22%) |

Projeto nanotest (Xdiag). Cartão gerado de `central/nossos-modelos.json` em 2026-12-14.
