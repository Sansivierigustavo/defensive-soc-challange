![Desafio técnico: Defensive Security Engineer](assets/cover.jpg)

# Desafio: Defensive Security Engineer

Repositório do desafio técnico da vaga de Defensive Security Engineer na Hous3.

O desafio avalia três coisas:

1. **Como a pessoa conduz a investigação.** Por onde entra na stack, o que correlaciona entre o edge e o WAF, o que aprofunda e quando para. A técnica sustenta essa condução: a telemetria da API e a detecção que sai dela.
2. **A linha de raciocínio.** Cada conclusão nasce de uma hipótese, de uma consulta e de uma evidência. Falso positivo e inconclusivo fazem parte da avaliação.
3. **Como entrega.** O relatório serve para decidir o que fazer agora. A detecção serve para o próximo caso parecido: comportamento, telemetria nomeada e falso positivo declarado.

Fechar um veredito cedo, ou empilhar alerta do WAF, não substitui nenhuma das três. Uma conclusão grave omitida no relatório, uma detecção que só casa o IP ou a regra do CRS deste intervalo, ou um relatório que as notas não sustentam, pesa contra.

## Terreno técnico

As habilidades da vaga são o terreno do teste, não uma lista para marcar.

| Terreno | Onde aparece na condução |
| --- | --- |
| Telemetria | Access log do nginx, alerta do ModSecurity, evento da API quando existir |
| Investigação | Triagem no dashboard, cruzamento com o que chegou na API, confiança e lacuna |
| Detecção | Regra de comportamento, campo do índice, o que no tráfego legítimo da API não pode disparar |

O detalhe de cada terreno está na pasta correspondente. A nota está em [`docs/rubrica.md`](docs/rubrica.md). Quem corrige a entrega segue [`docs/avaliacao.md`](docs/avaliacao.md).

## Como o desafio funciona

1. Ler o [briefing](docs/briefing.md) e as [regras de engajamento](docs/regras-de-engajamento.md).
2. Confirmar a stack, a janela e o canal de dúvida em [`docs/escopo.md`](docs/escopo.md). Fora dessa lista, não há investigação.
3. Investigar só os índices publicados. A API não se testa de novo: o tráfego já está na telemetria.
4. Entregar três peças:
   - [`entregas/relatorio.md`](entregas/relatorio.md), a partir de [`docs/template-relatorio.md`](docs/template-relatorio.md). É o relatório como iria para o cliente.
   - [`entregas/notas.md`](entregas/notas.md), a partir de [`docs/template-notas.md`](docs/template-notas.md). É o caderno da investigação, com a ordem das decisões.
   - Uma ou mais detecções em `entregas/deteccoes/`, a partir de [`docs/template-deteccao.md`](docs/template-deteccao.md).
5. Evidência redactada em `entregas/evidencias/`.

Prova é mínima: o recorte de evento que sustenta a frase. Export do índice, segredo, token e dado pessoal não entram no repositório. Fechar um alerta do WAF como falso positivo, com a consulta que derrubou a hipótese, é uma entrega completa.

## Layout

```
docs/           briefing, regras, escopo, rubrica, avaliação e templates
telemetria/     a stack: fontes, campos e o que cada sensor prova
investigacao/   terreno de triagem e linha do tempo
deteccao/       terreno da regra e do falso positivo
entregas/       relatório, notas, detecções e evidências
```

## O que não entra no git

Export do OpenSearch, `.pcap`, `.evtx`, `.env`, chave, token, cookie e trecho de log com corpo completo, dado pessoal ou segredo. O [`.gitignore`](.gitignore) já cobre o caso comum. Evidência no relatório mostra o evento e omite segredo e dado pessoal.
