# Our models (Xdiag)

Small medical AI models trained in the nanotest project, working in Brazilian Portuguese.

Our rule: **we use the best version and publish the one before it.** What goes public is the LoRA adapter, the model card and the numbers. No ultrasound screen, report or patient data is published.

| Model | What it does | Base | Weights (Hugging Face) |
|---|---|---|---|
| [Caliper F12](caliper-f12/) | Fetal biometry and obstetric pre-report from the ultrasound screen | Qwen3.5 4B | [XdiagTecnologias/caliper-f12](https://huggingface.co/XdiagTecnologias/caliper-f12) |
| [Porteiro v2](porteiro-v2/) | Tells which plane a fetal ultrasound screen shows | Qwen3.5 0.8B | [XdiagTecnologias/porteiro-v2](https://huggingface.co/XdiagTecnologias/porteiro-v2) |
| [Qwen3.5 4B lido](qwen3.5-4b-lido/) | Knowledge of the Brazilian SUS clinical protocols (PCDT) | Qwen3.5 4B | [XdiagTecnologias/qwen3.5-4b-lido](https://huggingface.co/XdiagTecnologias/qwen3.5-4b-lido) |

Each folder has the model card and the adapter configuration; the weights are on Hugging Face. Research models: they do not replace the exam or the physician's report. License: Apache 2.0, the same as the base models.

---

# Em português: nossos modelos (Xdiag)

Modelos pequenos de IA médica que treinamos no projeto nanotest, em português do Brasil.

A regra do projeto: **usamos a melhor versão e publicamos a anterior.** O que vai a público é o adaptador LoRA, o cartão do modelo e os números. Nenhuma tela, laudo ou dado de paciente é publicado.

| Modelo | O que faz | Base | Pesos (Hugging Face) |
|---|---|---|---|
| [Caliper F12](caliper-f12/) | Biometria fetal e pré-laudo obstétrico pela tela do ultrassom | Qwen3.5 4B | [XdiagTecnologias/caliper-f12](https://huggingface.co/XdiagTecnologias/caliper-f12) |
| [Porteiro v2](porteiro-v2/) | Diz qual é o plano da tela do ultrassom fetal | Qwen3.5 0,8B | [XdiagTecnologias/porteiro-v2](https://huggingface.co/XdiagTecnologias/porteiro-v2) |
| [Qwen3.5 4B lido](qwen3.5-4b-lido/) | Conhecimento dos protocolos clínicos do SUS (PCDT) | Qwen3.5 4B | [XdiagTecnologias/qwen3.5-4b-lido](https://huggingface.co/XdiagTecnologias/qwen3.5-4b-lido) |

Cada pasta tem o cartão do modelo e a configuração do adaptador. Os pesos ficam no Hugging Face.

Modelos de pesquisa. Não substituem o exame nem o laudo do médico.

Licença: Apache 2.0, a mesma dos modelos-base.
