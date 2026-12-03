# Detecção

Copie este arquivo para `entregas/deteccoes/<nome-curto>.md` e preencha. Um arquivo por comportamento. Apague as instruções entre colchetes.

A regra tem que ser implementável por quem não leu as notas. O raciocínio longo fica no caderno. Aqui ficam o comportamento, o teste no laboratório e o YAML.

## Comportamento

[Uma frase. O que a regra pega, em que janela, e o que ela ignora de propósito.]

## Telemetria

[Index pattern, `event.dataset` e campos, como em `telemetria/README.md`. Fuso UTC. Se o campo necessário não está na fonte, escreva a lacuna aqui e não finja a condição no YAML.]

## Teste no laboratório

- **Deve casar:** [timestamp ou `http.request.id` do evento confirmado nas notas]
- **Não deve casar:** [pedido que a investigação descartou, ou o tráfego legítimo da API que a regra precisa poupar]

## Consulta no Discover

[Index pattern e a DQL ou Lucene que você rodou. A mesma consulta tem que bater com o YAML.]

## Falso positivo

[Um caso concreto. “Usuário administrativo” sem dizer qual ação legítima do laboratório se parece com o comportamento não serve.]

## Regra

[Sigma. `logsource.product` é `nginx` para `edge.access` ou `modsecurity` para `edge.waf`. Os nomes em `detection` são os campos do índice (`url.path`, `http.response.status_code`, `http.request.id`). Tag ATT&CK só da técnica que o pedido sustenta. `falsepositives` repete o caso da seção acima, numa linha.]

```yaml
title:
id:
status: experimental
description:
logsource:
  category: webserver
  product: nginx
detection:
  selection:
    url.path: /caminho
  condition: selection
falsepositives:
  -
level:
tags: []
```
