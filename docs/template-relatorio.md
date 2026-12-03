# Relatório: Defensive Security Engineer

Copie este arquivo para `entregas/relatorio.md` e preencha. Apague as instruções entre colchetes.

Este é o documento para o cliente. A ordem da investigação, as hipóteses e os descartes ficam em [`template-notas.md`](template-notas.md). A regra fica em `entregas/deteccoes/`. Aqui entra só o que alguém precisa para decidir e corrigir.

## Resumo

[Cinco a dez linhas. O que aconteceu no laboratório, com que confiança, e o que fazer primeiro. Sem lista de consulta.]

| Conclusão | Confiança | Severidade | Onde |
| --- | --- | --- | --- |
| | alta, média ou baixa | | |

Severidade: crítica, alta, média, baixa ou informativa. A severidade acompanha o impacto descrito na conclusão, não a severidade da regra do CRS. Falso positivo entra na tabela com severidade informativa quando for a conclusão principal.

## Escopo

[O que foi investigado, a janela, as fontes e os papéis. O que ficou de fora.]

## Linha do tempo

[Só os eventos que sustentam o resumo. Horário com fuso, fonte do log e uma frase do que o evento mostra. Lacuna relevante entra como lacuna, com o intervalo em que a fonte falta.]

| Quando | Fonte | Evento |
| --- | --- | --- |
| | | |

## Metodologia

[Um parágrafo. Como a telemetria foi entendida e o que foi feito à mão. O caderno completo está nas notas.]

## Conclusões

Da mais grave à menos grave. Repita o bloco. Se a conclusão principal for falso positivo, um bloco basta, e ele diz o que o alerta viu e o que a consulta mostrou no lugar.

### [Título curto, dizendo o que aconteceu]

- **Severidade:**
- **Confiança:** [alta, média ou baixa]
- **Onde:** [caminho, método, fonte: edge.access, edge.waf ou evento da API]
- **O que se sabe:** [fato com evidência]
- **O que se supõe:** [e o que falta para fechar]
- **Impacto:** [o que isso muda no laboratório]
- **Evidência:** [caminho em `entregas/evidencias/`, redactado]

## Contenção e correção

[Ordem curta, alinhada ao resumo. Cada item diz a ação neste ambiente e qual conclusão a justifica. Indicador de contenção imediata (hash, IP, domínio) fica nesta lista, separado da regra de comportamento. Não transforme lacuna de log em ação.]

## Detecções

| Regra | Comportamento | Arquivo |
| --- | --- | --- |
| | | `entregas/deteccoes/` |

## Limitações

[O que a telemetria e a janela não permitiram afirmar. Sem transformar limitação em conclusão.]
