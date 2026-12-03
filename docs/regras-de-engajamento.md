# Regras de engajamento

O desafio só existe dentro da stack publicada em [`escopo.md`](escopo.md). Tudo fora dessa lista está fora da investigação.

## Permitido

- Leitura no OpenSearch Dashboards: dashboard **SOC · Edge Overview**, Discover e consulta DQL ou Lucene sobre os index patterns do escopo. A consulta responde uma pergunta nomeada nas notas.
- Busca de leitura no Dev Tools, limitada a esses mesmos índices.
- Regra em Sigma para o comportamento que a investigação sustenta, no formato de [`template-deteccao.md`](template-deteccao.md), com a consulta do Discover que a prova.
- Consulta a documentação pública (ATT&CK, OWASP CRS, referência de campo) como vocabulário. A prova do que aconteceu continua sendo o evento do laboratório.
- Prova mínima: o recorte que mostra o evento, com o menor dado possível.

## Proibido

- Material que não esteja em `escopo.md`.
- Qualquer tráfego novo contra a API, o edge ou outro host. Isso inclui repetir um payload visto no log para “ver se funciona”.
- Scan, força bruta, exploração, phishing e contato com IP ou identidade citada no evento.
- Tratar a classe do CRS (`waf.attack_types`) ou um enriquecimento externo como prova de que a API foi comprometida.
- Escrita no cluster e alteração de objeto salvo da console.
- Commit de export bruto, de segredo, token, cookie, corpo de requisição completo, dado pessoal ou dado de cliente.

## Quando parar

Pare na hora se o evento sair do laboratório, se surgir credencial ou dado de cliente, ou se a telemetria apontar para um sistema que não é esta API. Registre a hora e avise o canal do escopo. Não aprofunde esse fio.

## Entrega

O material fica neste repositório, na branch e no prazo combinados no escopo. Três peças: o relatório para o cliente, as notas com a linha de raciocínio, e as detecções. Evidência redactada.
