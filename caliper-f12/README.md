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

# Caliper F12: fetal biometry from the ultrasound screen (Brazilian Portuguese)

*Português abaixo.*

**Fetal biometry and obstetric pre-report from the ultrasound screen.** Reads an obstetric ultrasound screen and returns the biometry (BPD, OFD, AC, FL), the Doppler indices (umbilical artery, MCA, uterine arteries, ductus venosus), the fetal heart rate and the amniotic fluid. It reads the number the machine printed and, when that number is covered, measures from the calipers on the image.

> This is the **previous** version of the model we use. Our rule: we use the best version and publish the one before it.
> The version in use today is **F12b**. Its result: a single adapter; measuring error BPD 1.67 mm, OFD 2.04, FL 1.44, AC 6.21; gestational age from the measured screen right in 94% of a 414-exam test set, one point below the 95% ceiling.

## What it does

- **Input:** an obstetric ultrasound screen (image) and the task question (in Portuguese).
- **Output:** the measurements as short text, in mm, cm/s or bpm, per structure.
- **Base model:** [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B), Apache 2.0 license.
- **Language:** Brazilian Portuguese (prompts and answers).

## How it was trained

- **This version:** continues from epoch 2; 6,226 screens in 14,247 examples (10,247 Doppler, FHR and fluid, plus 4,000 biometry to avoid forgetting); LoRA rank 32, learning rate 5e-5, one epoch; 11.2 h on one RTX 3080 Ti at 180 W.
- **Data:** screens from a legacy clinical archive of obstetric ultrasound, with the ground truth taken from the signed report; split by patient (10% test, fixed seed).
- **Against shortcuts:** for the measuring task the box with the printed number is covered, so the model only sees the calipers, the ruler and the short label.

## Result of this version

reads Doppler, FHR and amniotic fluid almost without error; the measured AC got worse than in epoch 2. (Project studies E38.)

## Limitations

- the measured AC is worse than in epoch 2 (6.97 mm mean error).
- fluid measurement is not report-grade (AFI 0.76 cm mean error).
- no case-by-case review by a physician yet.
- Research model. It does not replace the exam or the physician's report.

## What is not published

Only the adapter and this card. No ultrasound screen, report or patient data is published.

---

# Em português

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
