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
