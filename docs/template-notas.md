# Notas da investigação

Copie este arquivo para `entregas/notas.md` e preencha. Apague as instruções entre colchetes.

Este é o caderno. Ele não substitui o relatório. Quem avalia usa estas notas para ver a condução e a linha de raciocínio, e confere se o relatório e a detecção seguem daqui.

## Ordem do trabalho

[Lista curta, em ordem. O que você fez primeiro, o que isso mostrou e o que você decidiu fazer depois. Inclua hora aproximada se a janela for apertada.]

1.

## Mapa da telemetria

[Quais index patterns têm evento no intervalo, o que cada um prova, o fuso (UTC) e qual lacuna você encontrou. Fato observado separado do que você supôs. O contrato das fontes está em `telemetria/README.md`.]

## Hipóteses

Uma linha por hipótese, tenha virado conclusão ou não.

| Hipótese | Por que surgiu | Consulta | Desfecho |
| --- | --- | --- | --- |
| | | | confirmada, descartada ou inconclusiva |

No descarte e no inconclusivo, uma frase de motivo abaixo da tabela ou na própria célula. “Não deu tempo” serve se for verdade; “não achei” sem dizer o que foi olhado não serve. Falso positivo é um desfecho confirmado: escreva o que derrubou o alerta.

## Decisões de consulta

| Pergunta que eu tinha | Index pattern e consulta | O que a saída mudou na condução |
| --- | --- | --- |
| | | |

Consulta que rodou e não mudou nada também entra, com esse desfecho.

## Conclusões, da hipótese ao relatório

Repita por conclusão que entrou no relatório.

### [Mesmo título do relatório]

- **Observação:** [o que você viu antes de consultar]
- **Hipótese:**
- **O que confirmaria:**
- **O que derrubaria:**
- **O que foi feito:**
- **Evidência:** [caminho do arquivo]
- **Conclusão:**
- **Confiança:** [alta, média ou baixa, e o que falta para subir]
- **Por que esta severidade:**

## Detecções

[Para cada arquivo em `entregas/deteccoes/`: qual comportamento ela cobre, qual evento deve casar, qual pedido legítimo ou descartado não deve casar. Se você decidiu não escrever regra para um fio, diga o motivo.]

## O que ficou de fora do relatório

[Ponto que você viu e decidiu não promover a conclusão. Motivo: falso positivo, impacto baixo demais, prova insuficiente. Se não houve, escreva isso.]

## Parada

[Onde você parou de aprofundar e por quê. Prova mínima já obtida, fim da janela, lacuna de telemetria, ou dado que não deveria aparecer.]
