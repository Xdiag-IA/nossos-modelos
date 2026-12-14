# Nossos modelos (Xdiag)

Modelos pequenos de IA médica que treinamos no projeto nanotest, em português do Brasil.

A regra do projeto: **usamos a melhor versão e publicamos a anterior.** O que vai a público é o adaptador LoRA, o cartão do modelo e os números. Nenhuma tela, laudo ou dado de paciente é publicado.

| Modelo | O que faz | Base | Pesos (Hugging Face) |
|---|---|---|---|
| [Caliper F12](caliper-f12/) | Biometria fetal e pré-laudo obstétrico pela tela do ultrassom | Qwen3.5 4B | [xdiag-ai/caliper-f12](https://huggingface.co/xdiag-ai/caliper-f12) |
| [Porteiro v2](porteiro-v2/) | Diz qual é o plano da tela do ultrassom fetal | Qwen3.5 0,8B | [xdiag-ai/porteiro-v2](https://huggingface.co/xdiag-ai/porteiro-v2) |
| [Qwen3.5 4B lido](qwen3.5-4b-lido/) | Conhecimento dos protocolos clínicos do SUS (PCDT) | Qwen3.5 4B | [xdiag-ai/qwen3.5-4b-lido](https://huggingface.co/xdiag-ai/qwen3.5-4b-lido) |

Cada pasta tem o cartão do modelo e a configuração do adaptador. Os pesos ficam no Hugging Face.

Modelos de pesquisa. Não substituem o exame nem o laudo do médico.

Licença: Apache 2.0, a mesma dos modelos-base.
