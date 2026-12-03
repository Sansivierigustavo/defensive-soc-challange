# Briefing

O laboratório é a stack de monitoramento em [OpenSearch Dashboards](http://44.223.30.178:5601). Ela observa a API do desafio de Offensive Security Engineer: access log do nginx e alerta do ModSecurity na borda. O contrato das fontes e dos campos está em [`../telemetria/README.md`](../telemetria/README.md). Janela, prazo e canal de dúvida estão em [`escopo.md`](escopo.md).

Você não ataca a API. O tráfego já está no índice. O trabalho é dizer quais ataques chegaram, o que dá para sustentar com o log, e qual detecção pegaria o próximo caso parecido.

A Hous3 olha três coisas, nesta ordem de importância prática: como você conduz a investigação, se a linha de raciocínio fecha, e se o relatório e a detecção são utilizáveis por quem vai decidir e por quem vai operar. Quantidade de alerta do WAF e quantidade de IP não ganham de nenhuma das três.

## O que entregar

1. **Relatório** em `entregas/relatorio.md`, a partir de [`template-relatorio.md`](template-relatorio.md). É o documento que você entregaria ao cliente. Resumo que prioriza, linha do tempo que sustenta a conclusão, impacto na API, contenção e correção. Sem diário de bordo aqui.
2. **Notas** em `entregas/notas.md`, a partir de [`template-notas.md`](template-notas.md). É o caderno da investigação: ordem do trabalho, mapa do que cada fonte cobre, hipótese, consulta no Discover, o que confirmou, o que descartou e por quê. A conclusão do relatório tem que caber nestas notas.
3. **Detecção** em `entregas/deteccoes/`, a partir de [`template-deteccao.md`](template-deteccao.md). Uma regra por comportamento que você defenderia em produção. A regra casa o comportamento, nomeia o campo do índice e declara o falso positivo. IP de origem e id de regra do CRS podem entrar na contenção do relatório; não substituem a regra.
4. **Evidência** em `entregas/evidencias/`: recorte de evento, consulta ou print já limpo. Sem token, senha, cookie, corpo completo ou dado pessoal.

## O que uma boa entrega mostra

No relatório:

- Dá para saber o que chegou na API e o que fazer primeiro sem ler o caderno.
- Alerta do WAF e efeito na API estão separados. `DetectionOnly` não é bloqueio.
- Cada conclusão separa fato de suposição e declara a confiança.
- A severidade acompanha o impacto na API, não a severidade da regra do CRS nem o painel de attack types.
- A evidência prova aquela frase e não vaza segredo.
- A contenção cabe no que foi demonstrado. Fonte ausente não vira comprometimento.

Nas notas:

- Dá para reconstruir a ordem da investigação, a partir do dashboard e das consultas.
- Cada conclusão do relatório começa numa hipótese, não num alerta colado.
- Hipótese derrubada aparece, com o motivo. Falso positivo do CRS é desfecho, não falha.
- A consulta está amarrada a uma pergunta e a um index pattern. A saída que não mudou nada também entra, com esse desfecho.

Na detecção:

- A consulta no Discover casa o evento que a investigação confirmou e fica quieta no que foi descartado, inclusive no tráfego legítimo da API que passa pelo mesmo edge.
- O campo que ela lê existe na fonte. Se a fonte não tem o campo, a regra declara a lacuna.

## Dúvida e parada

Dúvida de escopo vai pelo canal escrito em `escopo.md`. Se aparecer dado real de cliente, credencial de produção, ou telemetria de outro sistema, pare, registre a hora nas notas e avise pelo mesmo canal. Não investigue esse material além do necessário para descrever a parada.
