# Investigação

Terreno de triagem na stack descrita em [`../telemetria/README.md`](../telemetria/README.md). Não há cota de ataque nem de técnica. Na condução, o que conta é se o mapa das fontes gerou a consulta. No raciocínio, se a hipótese foi confirmada ou descartada com o access log e o alerta lado a lado. No relatório, se dá para decidir o que fazer na API com a confiança que o texto declara. A lista abaixo é o vocabulário da vaga, não um roteiro.

## Por onde entrar

O dashboard **SOC · Edge Overview** é a porta de entrada: volume, status, caminho, IP e a classe que o CRS atribuiu. Cada painel responde uma pergunta de triagem. A conclusão não é o recorte do painel.

O alerta do WAF diz qual regra disparou (`waf.rules.id`, `waf.attack_types`). O motor está em DetectionOnly. A pergunta seguinte é o que o edge fez com essa requisição, no `edge.access`: status, upstream e caminho. Sem esse cruzamento, o ataque é uma etiqueta.

## Linha do tempo

`@timestamp` em UTC. A ordem que importa é a do pedido na API, não a ordem em que os painéis foram abertos. Access log e alerta do mesmo `http.request.id` são o mesmo pedido visto por dois sensores. Evento que não move a conclusão fica nas notas.

Lacuna entra como fato sobre a telemetria: `soc-api-events-*` sem documento, campo vazio ou intervalo sem access log. Lacuna reduz o que se pode afirmar sobre o efeito dentro da API. Lacuna não é, por si, evidência de ataque.

## O que chegou na API

Quais caminhos, métodos e clientes entram na conclusão, e quais foram olhados e ficaram de fora. Um bom texto mostra os dois. Tráfego comum da API passa pelo mesmo edge e pelo mesmo CRS: o teste de uma hipótese compara o pedido suspeito com esse tráfego, em vez de tratar todo alerta como incidente.

Status HTTP e `upstream.status` dizem o desfecho observado na borda. O que a aplicação fez por dentro só se afirma com evento de `soc-api-events-*` ou com o que o access log de fato mostra. O resto fica como suposição, com a confiança correspondente.

## Confiança

Alta, média ou baixa, com o que falta para subir. Conclusão de baixa confiança pode entrar no relatório se o texto disser isso e se a contenção não tratar suposição como fato. Inconclusivo é um estado válido.

## ATT&CK

Tática e técnica nomeiam o comportamento que o log mostra. A tag acompanha um pedido, não a lista de `waf.attack_types`. Matriz preenchida a partir do painel do WAF, sem o access log ao lado, não conta como investigação.

## Falso positivo

Caminho explícito. A hipótese “o CRS etiquetou tráfego legítimo da API” ou “a regra olhou o campo errado” se testa com a mesma disciplina da hipótese de ataque. Fechar um alerta como falso positivo, com a consulta que o derrubou, é uma investigação completa.

## O que fica no relatório

Para cada conclusão: onde na API, o que se sabe, o que se supõe, impacto, confiança, evidência redactada e a ação que essa evidência sustenta. A consulta DQL fica nas notas.
