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
- ultrasound
- obstetrics
- vision
---

# Caliper, versão F12

**Biometria fetal e pré-laudo obstétrico pela tela do ultrassom.** Lê a tela do ultrassom obstétrico e devolve as medidas da biometria (DBP, DOF, CA, fêmur), o Doppler (umbilical, ACM, uterinas, ducto venoso), a FC e o líquido amniótico. Lê o número que o aparelho escreveu e mede pelas cruzes quando o número está coberto.

> Esta é a versão **anterior** à que usamos. A regra do projeto é usar a melhor versão e publicar a anterior.
> A versão em uso hoje é a **F12b**. Resultado dela: um adaptador só; medir DBP 1,67 mm, DOF 2,04, fêmur 1,44, CA 6,21; IG medindo a tela 94% no teste de 414, a um ponto do teto de 95%.

## O que faz

- **Entrada:** uma tela de ultrassom obstétrico (imagem) e a pergunta da tarefa.
- **Saída:** as medidas em texto curto, em mm, cm/s ou bpm, por estrutura.
- **Modelo-base:** [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B), licença Apache 2.0.

## Como foi treinado

- **Nesta versão:** continua a época 2; 6.226 telas em 14.247 exemplos (10.247 de Doppler, FC e líquido, e 4.000 de biometria para não esquecer); LoRA rank 32, taxa 5e-5, uma passada; 11,2 h numa RTX 3080 Ti a 180 W.
- **Dados:** telas do acervo legado de ultrassom obstétrico, com o valor certo tirado do laudo; separadas por paciente (10% de teste, sorteio fixo). No F12b: 6.226 telas em 22.699 exemplos (biometria lida e medida, Doppler, FC e líquido).
- **Cuidado contra atalho:** para medir, a caixa com o número fica coberta; o modelo só vê as cruzes, a régua e o rótulo curto.

## Resultado desta versão

passa a ler Doppler, FC e líquido quase sem erro; a CA medida piorou. (Estudos E38 do projeto.)

## Limites

- a CA medida piorou em relação à época 2 (6,97 mm de erro médio).
- mede o líquido sem precisão de laudo (ILA com 0,76 cm de erro médio).
- falta a leitura do médico caso a caso.
- Modelo de pesquisa. Não substitui o exame nem o laudo do médico.

## O que não vai junto

Só o adaptador e este cartão. Nenhuma tela, laudo ou dado de paciente é publicado.

## Versões

| Versão | Data | Situação | Resultado |
|---|---|---|---|
| época 1 | 2026-12-07 | anterior | ler resolvido (100% até 2 mm); medir DBP 2,24 mm, CA 8,02, fêmur 2,21 |
| época 2 | 2026-12-08 | anterior | medir CA 5,72 mm e DOF 2,35; IG 84% no teste de 414 exames |
| F12 | 2026-12-09 | anterior | passa a ler Doppler, FC e líquido quase sem erro; a CA medida piorou |

Projeto nanotest (Xdiag). Cartão gerado de `central/nossos-modelos.json` em 2026-12-14.
