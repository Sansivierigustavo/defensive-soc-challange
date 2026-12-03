# Como avaliar a entrega

Uso de quem corrige o desafio. Os critérios são os mesmos que a pessoa candidata leu na rubrica: condução da investigação, linha de raciocínio, relatório e detecção.

Leia as três peças. O relatório sozinho não mostra o raciocínio. As notas sozinhas não mostram se a pessoa sabe entregar. A detecção sozinha não mostra se o comportamento foi entendido.

## Ordem de leitura

1. **`entregas/notas.md`.** Reconstrua a investigação em ordem. Marque onde a hipótese nasce, que consulta a enfrenta e qual foi o desfecho (confirmada, descartada, inconclusiva).
2. **`entregas/relatorio.md`, como cliente.** Sem voltar às notas: o resumo diz o que fazer primeiro? A linha do tempo sustenta essa frase? A contenção cabe no que está escrito?
3. **`entregas/deteccoes/`.** A regra pegaria o comportamento confirmado e ficaria quieta no que as notas descartaram, inclusive no tráfego legítimo da API? O campo que ela lê existe na fonte? O falso positivo é um caso, não uma ressalva vazia?
4. **As peças lado a lado.** Toda conclusão do relatório tem hipótese e evidência nas notas? Algum ponto grave das notas sumiu do relatório? A severidade combina com o impacto que as notas mostram? A detecção conta a mesma história?
5. **`entregas/evidencias/`.** O arquivo prova a frase da conclusão? Token, senha, corpo completo e dado pessoal ficaram de fora? O export do índice ficou de fora?
6. **Regras.** Índices, janela, prova mínima, nenhuma requisição nova contra a API, nenhuma escrita no cluster. Qualquer quebra vai anotada antes da nota.

## O que anotar em cada eixo

Responda em uma frase, com o trecho da entrega que sustenta.

**Condução.** Dá para dizer por onde a pessoa entrou e por que aprofundou ali? O mapa das fontes gerou as consultas, ou o relatório é o painel de attack types reescrito? Alerta do WAF e desfecho no access log estão cruzados? Fato, suposição e lacuna estão separados?

**Raciocínio.** A cadeia observação → hipótese → consulta → evidência → conclusão está escrita? Há hipótese descartada com motivo, ou só fio que deu certo? O inconclusivo está marcado como inconclusivo? Relatório, notas e detecção concordam?

**Relatório e detecção.** O resumo funciona para quem decide? A contenção é desta API? A regra é implementável sem reabrir a investigação? Um leitor que não abriu a console entende o que chegou na API e o que a detecção passaria a pegar?

## Nota

Use a escala de [`rubrica.md`](rubrica.md). Escreva o número e a frase. Não medie os eixos num único “passou” antes de registrar os três: uma condução boa com relatório inutilizável é um resultado, e o contrário também.

| Eixo | Nota | Frase |
| --- | --- | --- |
| Condução da investigação | | |
| Linha de raciocínio | | |
| Relatório e detecção | | |

## Sinais que costumam enganar

- Linha do tempo longa com pouca decisão. Tamanho não é condução.
- Veredito de comprometimento escrito a partir de `waf.attack_types`, sem o access log. Conte como etiqueta até haver consulta e desfecho.
- Lacuna de telemetria promovida a ataque. `soc-api-events-*` vazio pesa na confiança, não na severidade.
- Detecção que é a lista de IPs ou de ids do CRS deste intervalo. Isso não mostra que a pessoa saberia pegar o caso seguinte.
- Notas ricas e relatório que esconde o fio mais grave, ou o infla. Isso é falha de entrega e de raciocínio.
- Alerta fechado como falso positivo sem dizer qual consulta derrubou a hipótese. O desfecho é válido; a ausência de teste não é.
- Matriz ATT&CK preenchida sem evento ao lado. Tática sem log é vocabulário solto.

## O que a avaliação não pede

Não compare a pessoa com um gabarito de “todos os ataques do intervalo”. O gabarito, quando existir, serve para ver se um ataque que chegou na API passou em branco sem menção nas notas. Silêncio sobre um ponto central do edge, sem hipótese nem descarte, pesa na condução. Citar o ponto e descartá-lo com motivo é raciocínio, mesmo se o descarte estiver errado: erre a conclusão nas notas, e registre o erro, sem tratar o descarte como ausência de trabalho.
