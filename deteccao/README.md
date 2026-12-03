# Detecção

Terreno da regra em cima das fontes de [`../telemetria/README.md`](../telemetria/README.md). Na avaliação, a detecção entra na entrega quando o arquivo mostra qual comportamento ela pega, qual campo do índice ela lê e qual tráfego legítimo da API ela precisa poupar. YAML sem a consulta que o prova no Discover não pontua. Decidir não escrever regra para um fio, com motivo nas notas, é uma decisão válida.

## Comportamento

A regra descreve o pedido, ou a sequência curta de pedidos, que a investigação isolou: método, caminho, um trecho estável do que foi enviado, a combinação com o status ou com o upstream. `source.ip` e `waf.rules.id` deste laboratório servem à contenção no relatório. Uma regra cujo único critério é esse IP, ou a classe `waf.attack_types` já calculada pelo CRS, não mostra detecção: ela não pega o mesmo comportamento amanhã, vindo de outro cliente, e não explica por que o tráfego normal da API ficaria de fora.

## Telemetria

Fonte e campo como em `telemetria/README.md`. A regra diz se lê `edge.access`, `edge.waf`, ou os dois ligados por `http.request.id`. Janela coerente com o intervalo em que o comportamento aconteceu. Se o campo só existiria em `soc-api-events-*` e essa fonte não tem o evento, o arquivo declara a lacuna. Condição sobre campo ausente não é cobertura.

## Falso positivo

Um caso nomeado, visto no access log: um pedido legítimo da API que compartilha caminho, método ou agente com o comportamento e que a regra não pode disparar. “Pode haver falso positivo” não basta.

## Teste

A regra tem uma consulta no Discover que casa o evento confirmado e uma consulta, ou o mesmo filtro, que não casa o evento descartado. Os dois saem das notas, com o index pattern. Sem esse par, a regra é uma hipótese de detecção, e o relatório não a apresenta como pronta.

## Formato

Sigma, no molde de [`docs/template-deteccao.md`](../docs/template-deteccao.md), mais a consulta DQL ou Lucene usada no laboratório. Um arquivo por comportamento, em `entregas/deteccoes/`. Tag ATT&CK só da técnica que o pedido sustenta. Nível da regra acompanha o impacto que o relatório descreveu, não o `waf.rules.severity`.

## Evidência

Guarde em `entregas/evidencias/` o recorte do evento que deve casar e, quando couber, o recorte do que não deve. Remova token, senha, cookie, corpo completo e dado pessoal antes do commit. Export do índice não vai para o git.
