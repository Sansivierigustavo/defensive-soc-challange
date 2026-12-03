# Rubrica

Três eixos, cada um de 0 a 3. A nota lê o relatório, as notas de raciocínio, as detecções e a evidência juntos. Volume de evento, volume de consulta e volume de indicador não sobem nota.

| Nota | Significado |
| --- | --- |
| 0 | Eixo ausente, ou a entrega quebra a regra de engajamento. |
| 1 | Há material, mas não dá para confiar: a condução não se reconstrói, o raciocínio não liga hipótese a conclusão, ou a entrega não serve para decidir nem para detectar. |
| 2 | O eixo fecha. Outra pessoa do time entende o que foi feito, por que a conclusão é essa, o que fazer agora e o que a regra pegaria depois. |
| 3 | Além do item anterior: a pessoa prioriza, explicita o que não sabe e separa fato de suposição. O relatório, as notas e a detecção contam a mesma história. |

## 1. Condução da investigação

A pergunta é se a pessoa investigou, não se rodou busca.

Olhamos a ordem: entendeu o que o edge e o WAF registram, escolheu o que aprofundar, cruzou o alerta com o access log, respeitou a console, parou quando a prova já bastava. O terreno técnico aparece aqui.

- Investigação: linha do tempo, caminho e lacuna entram quando o dashboard ou o alerta dá motivo. O teste de uma hipótese compara o pedido com o tráfego da API no mesmo intervalo. Classe do CRS não substitui o desfecho no access log. Lacuna de fonte, inclusive `soc-api-events-*` sem evento, fica registrada como lacuna.
- Detecção: a regra nasce do comportamento que a condução isolou. IP, id de regra do CRS e regra de comportamento são decisões diferentes, e as notas mostram isso.

Nota 1: painel reproduzido como lista de achados, ou cobertura que ignora o access log do próprio mapa. Nota 3: dá para ver por que o tempo foi para um pedido e não para outro, e a API não foi testada de novo.

## 2. Linha de raciocínio

A pergunta é se a conclusão está sustentada.

O caminho esperado, nas notas e refletido no relatório: observação, hipótese, consulta que confirmaria ou derrubaria, evidência, conclusão. Conclusão pode ser comprometimento, falso positivo ou inconclusivo.

Nota 1: a conclusão aparece pronta, sem origem, ou a evidência não mostra o que o texto afirma. Nota 3: hipóteses mortas estão escritas, a confiança declara o que falta, e nenhuma conclusão do relatório fica órfã das notas. Contradição entre as peças segura este eixo em 1, mesmo que o texto de cada uma pareça bom sozinho.

## 3. Relatório e detecção

A pergunta é se a Hous3 conseguiria usar a entrega.

O resumo diz o que chegou na API e o que fazer primeiro. A linha do tempo tem fonte e horário em UTC. A severidade é defendida pelo impacto, não por `waf.rules.severity` nem pelo painel de attack types. A contenção cabe na evidência. A detecção nomeia comportamento, campo e falso positivo, e aponta para o arquivo em `entregas/deteccoes/`. A evidência está redactada. O relatório não é o caderno: metodologia curta, sem despejo de consulta, sem IP solto sem contexto.

Nota 1: log comentado, tudo na mesma severidade, contenção genérica (“bloquear os IPs”), ou detecção que só repete `waf.attack_types` ou um IP deste intervalo. Nota 3: quem decide age pelo resumo, e quem opera a detecção implementa a regra sem perguntar de novo qual pedido ela deveria pegar.

## Sinal que encerra a avaliação

Material fora do escopo, tráfego novo contra a API ou contra um IP do log, escrita no cluster, ou segredo e dado pessoal no git. O eixo afetado vai a 0. Se o vazamento é a entrega inteira, a avaliação para.
