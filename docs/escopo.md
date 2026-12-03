# Escopo

A stack abaixo é o único laboratório do desafio. Ela monitora a API do desafio de Offensive Security Engineer. Janela, prazo, canal e branch seguem em branco até a Hous3 abrir a avaliação para uma pessoa.

| Campo | Valor |
| --- | --- |
| Candidato | |
| Janela | |
| Prazo de entrega | |
| Canal de dúvida e parada | |
| Branch de entrega | |

## Material em escopo

Liste só o que pode ser investigado. Enviar tráfego para a API, ou para qualquer outro host citado num log, está fora.

| Material | Tipo | Ambiente | Observação |
| --- | --- | --- | --- |
| http://44.223.30.178:5601 | OpenSearch Dashboards | laboratório | Única console. Leitura em Discover, dashboard e consulta de busca. |
| `soc-edge-access-*` | Access log do nginx | laboratório | `event.dataset: edge.access`. Requisição que o edge registrou. |
| `soc-edge-waf-*` | Alerta do ModSecurity | laboratório | `event.dataset: edge.waf`. OWASP CRS em DetectionOnly. |
| `soc-api-events-*` | Evento da API | laboratório | Entra na investigação se houver evento no intervalo. Índice vazio é lacuna, e a lacuna fica registrada. |

O ativo monitorado é a API atrás desse edge. O mapa de fontes, campos e fuso está em [`../telemetria/README.md`](../telemetria/README.md). Credencial da console, se passar a existir, chega pelo canal deste escopo e não entra no git.

## Fora de escopo

- A API em si: repetir requisição, explorar, varrer ou “confirmar” um ataque fora do log.
- IP, domínio, conta ou pessoa que apareçam num evento. Fonte pública ajuda a ler o evento; não é prova do que a API fez, e não autoriza scan nem contato.
- Índice interno do cluster: nome que começa com `.`, e `top_queries-*`.
- Escrita na stack: criar, alterar ou apagar índice, documento, dashboard, index pattern ou configuração. Dev Tools, se for usado, fica em busca de leitura.
- Produção e qualquer ambiente que não seja esta console.
