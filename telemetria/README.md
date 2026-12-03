# Telemetria

A stack de monitoramento do laboratório. A pessoa candidata investiga aqui os ataques contra a API do desafio de Offensive Security Engineer. A API é o ativo. O trabalho é leitura: o que o edge viu, o que o WAF classificou, e o que isso permite afirmar.

Console: [OpenSearch Dashboards](http://44.223.30.178:5601), instância `soc-dashboards`. O ponto de partida é o dashboard **SOC · Edge Overview**. Painel é mapa. Painel não é conclusão.

Fuso dos eventos: UTC, no campo `@timestamp`.

## Fontes

Índice diário, padrão `soc-<fonte>-AAAA.MM.DD`. O index pattern `soc-*` cobre as três fontes.

| Index pattern | `event.dataset` | O que é |
| --- | --- | --- |
| `soc-edge-access-*` | `edge.access` | Access log do nginx na borda. Uma linha por requisição que o edge registrou. |
| `soc-edge-waf-*` | `edge.waf` | Alerta do ModSecurity com OWASP CRS. Uma linha por regra que disparou. |
| `soc-api-events-*` | | Evento da aplicação, quando a fonte estiver indexada. |

`observer.type` separa o proxy (`edge.access`) do WAF (`edge.waf`). `observer.hostname` é o edge, não o cliente. O cliente está em `source.ip`.

O WAF está em `waf.engine_mode: DetectionOnly`. Alerta do CRS registra a regra. Não prova que a requisição foi barrada. O desfecho da requisição está no access log: `http.response.status_code`, `upstream.status`, `upstream.address`.

Quando o mesmo pedido aparece nas duas fontes, `http.request.id` é o elo.

## Campos que importam

Nomes como estão no índice. Campo que o Discover não mostra para o intervalo não entra na detecção como se existisse.

Access log (`edge.access`):

| Campo | Uso |
| --- | --- |
| `http.request.method` | Método |
| `url.path`, `url.query`, `url.original`, `url.domain` | O que foi pedido e para qual host |
| `http.response.status_code` | Status que o edge devolveu |
| `http.request.body.content` | Corpo, quando o edge gravou |
| `http.request.headers` | Cabeçalhos |
| `user_agent.original` | Agente |
| `source.ip`, `source.port` | Cliente |
| `upstream.address`, `upstream.status`, `upstream.response_time` | O que o edge encaminhou para a API |
| `http.request.id` | Correlação com o alerta do WAF |

Alerta do WAF (`edge.waf`):

| Campo | Uso |
| --- | --- |
| `waf.rules.id`, `waf.rules.message`, `waf.rules.tags` | A regra do CRS que disparou |
| `waf.attack_types` | Classe que o CRS atribuiu |
| `waf.anomaly_score`, `waf.rules.severity` | Score e severidade da regra, não do incidente |
| `waf.ruleset`, `waf.producer`, `waf.engine_mode` | Qual motor e em que modo |
| `url.path`, `url.query`, `http.request.method` | Onde a regra olhou |
| `http.response.status_code` | Status visto pelo WAF |
| `source.ip` | Cliente que o WAF atribuiu |
| `http.request.id` | Correlação com o access log |

`waf.attack_types` e o painel de attack types são a classificação do CRS. A conclusão do relatório diz o que a requisição fez na API, com o access log ao lado.

## Fora da telemetria do desafio

Índice que começa com `.` e o índice `top_queries-*` são telemetria interna do cluster. Não descrevem a API. Ficam fora da investigação.
