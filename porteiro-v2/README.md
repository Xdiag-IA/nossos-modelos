---
license: apache-2.0
base_model: Qwen/Qwen3.5-0.8B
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

# Porteiro v2: fetal ultrasound plane classifier

*Português abaixo.*

**Tells which plane a fetal ultrasound screen shows.** Looks at a fetal ultrasound screen and says whether it is head, abdomen, femur, umbilical artery, MCA, uterine artery, ductus venosus, amniotic fluid or fetal heart rate. "Porteiro" means gatekeeper: it routes only biometry screens to the measuring model. This version has no "other" class: every screen becomes one of the 9.

> This is the **previous** version of the model we use. Our rule: we use the best version and publish the one before it.
> The version in use today is **v3 with a 0.9 threshold**. Its result: 98.1% on the internal test set and 98.4% on "other"; on FETAL_PLANES_DB with the 0.9 threshold, 92.2% on known classes and 83.9% on "other".

## What it does

- **Input:** one ultrasound screen (image), with the on-screen text covered.
- **Output:** one word: the class of the screen.
- **Base model:** [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B), Apache 2.0 license.
- **Language:** Brazilian Portuguese (prompts and answers).

## How it was trained

- **This version:** 17,893 training and 2,828 test screens, 9 classes (no "other"); text covered by inpainting plus decoy marks; LoRA rank 32 including the vision tower, one epoch; about 8.5 h on one RTX 3080 Ti.
- **Data:** screens from a clinical obstetric ultrasound archive, with the class taken from the on-screen text by OCR, split by patient.
- **Against shortcuts:** all text, calipers and boxes are filled in from neighbouring pixels, with decoy marks taken from other screens, so the model cannot learn the class from the cover itself; a swap test checks this.

## Result of this version

98.0% on the internal test set; 99.3% on the known classes of the public FETAL_PLANES_DB (Barcelona); cannot say "none of these". (Project studies E39, E42.)

## Limitations

- cannot say "none of the 9": of 1,718 thorax screens in FETAL_PLANES_DB, 1,141 became abdomen.
- the most common confusions are femur vs abdomen and FHR vs umbilical artery.
- Research model. It does not replace the exam or the physician's report.

## What is not published

Only the adapter and this card. No ultrasound screen, report or patient data is published.

---

# Em português

# Porteiro, versão v2

**Dizer qual é o plano da tela do ultrassom fetal.** Olha a tela do ultrassom fetal e diz se ela é crânio, abdome, fêmur, umbilical, ACM, uterina, ducto venoso, líquido ou FC. Esta versão não tem a classe "outra": toda tela vira uma das 9.

> Esta é a versão **anterior** à que usamos. A regra do projeto é usar a melhor versão e publicar a anterior.
> A versão em uso hoje é a **v3 com limiar 0,9**. Resultado dela: 98,1% no acervo e "outra" 98,4%; no FETAL_PLANES_DB, com limiar 0,9, conhecidas 92,2% e "outra" 83,9%.

## O que faz

- **Entrada:** uma tela de ultrassom (imagem), com o texto da tela coberto.
- **Saída:** uma palavra: a classe da tela.
- **Modelo-base:** [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B), licença Apache 2.0.

## Como foi treinado

- **Nesta versão:** 17.893 telas de treino e 2.828 de teste, 9 classes (sem "outra"); cobertura por preenchimento e iscas; LoRA rank 32 com a visão, uma passada; cerca de 8,5 h numa RTX 3080 Ti.
- **Dados:** telas do acervo de ultrassom obstétrico, com a classe tirada do texto da tela por OCR, separadas por paciente.
- **Cuidado contra atalho:** todo o texto, as cruzes e a caixa são preenchidos pelos vizinhos, com marcas-isca de outras telas, para o modelo não acertar pela marca da cobertura; a prova de troca confere isso.

## Resultado desta versão

98,0% no acervo; 99,3% no FETAL_PLANES_DB (Barcelona) nas classes conhecidas; não sabe dizer "outra". (Estudos E39, E42 do projeto.)

## Limites

- não sabe dizer "não é nenhum dos 9": das 1.718 telas de tórax do FETAL_PLANES_DB, 1.141 viraram abdome.
- as trocas mais comuns são fêmur com abdome e FC com umbilical.
- Modelo de pesquisa. Não substitui o exame nem o laudo do médico.

## O que não vai junto

Só o adaptador e este cartão. Nenhuma tela, laudo ou dado de paciente é publicado.

## Versões

| Versão | Data | Situação | Resultado |
|---|---|---|---|
| v1 | 2026-12-08 | descartada | tarja preta entregava a classe (87,6% só pela máscara); parou no meio |
| v2 | 2026-12-09 | anterior | 98,0% no acervo; 99,3% no FETAL_PLANES_DB (Barcelona) nas classes conhecidas; não sabe dizer "outra" |
| v4 | 2026-12-12 | descartada | conjunto sem a cobertura; resultado inválido |
| v4c | 2026-12-13 | registro | melhor no tórax de fora, mas igual ao v3 no mesmo ponto de operação |

Projeto nanotest (Xdiag). Cartão gerado de `central/nossos-modelos.json` em 2026-12-14.
