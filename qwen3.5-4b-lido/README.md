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

# Qwen3.5 4B lido: Qwen3.5 4B after reading the Brazilian SUS clinical protocols

*Português abaixo.*

**Knowledge of the Brazilian public health system (SUS) clinical protocols, in Portuguese.** Qwen3.5 4B after continued pre-training on the clinical protocols and therapeutic guidelines (PCDT) of the Brazilian Ministry of Health. It answers questions about these protocols better, both open-ended and true/false. "Lido" means "well-read".

> No version of this model is in use today: clinical management got worse with the reading (project study E49), and everything goes to the base S5-nano, without the reading.

## What it does

- **Input:** a question in Portuguese.
- **Output:** the answer as text.
- **Base model:** [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B), Apache 2.0 license.
- **Language:** Brazilian Portuguese (prompts and answers).

## How it was trained

- **This version:** continued reading of the 17,279 texts of package A (62.5 million tokens); LoRA rank 48 on all linear layers, 1,024-token windows, one epoch, on one RTX 3080 Ti at 180 W.
- **Data:** 17,279 public texts (62.5 million tokens): PCDT and other SUS protocols.
- **Against shortcuts:** the evaluation uses the test split of PCDT-QA, which the model never read; open answers are graded by Claude Opus 5.5 as judge.

## Result of this version

true/false 68.1% (base 59.8%); open questions 61.4% (base 22%). (Project studies E23, E28.)

## Limitations

- the reading made the same model worse at clinical history taking (70.5 vs 77.5).
- on open questions the S5-nano version beat it (68.5% vs 61.4%).
- Research model. It does not replace the exam or the physician's report.

## What is not published

Only the adapter and this card. No ultrasound screen, report or patient data is published.

---

# Em português

# Qwen3.5 4B lido (Papagaio)

**Conhecimento dos protocolos clínicos do SUS em português.** O Qwen3.5 4B depois de ler os protocolos clínicos e diretrizes terapêuticas do Ministério da Saúde (pacote A). Responde melhor perguntas sobre esses protocolos, abertas ou de verdadeiro ou falso.

> Nenhuma versão deste modelo está em uso hoje: a conduta piorou com a leitura (E49), e tudo vai para o S5-nano de origem, sem leitura.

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
| S5-nano lido | 2026-12-07 | guardada | verdadeiro ou falso 71,2% (origem 65,6%); perguntas abertas 68,5% (origem 39,3%); conduta no CondutaBench 48,9 (origem 67,4), com dano em 19,7% (origem 10,9%) (E49) |

Projeto nanotest (Xdiag). Cartão gerado de `central/nossos-modelos.json` em 2026-12-14.
