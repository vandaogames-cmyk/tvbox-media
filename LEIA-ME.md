# TV Box - mídia das propagandas

Imagens que as TV Box mostram depois de ligar (tela 3). Elas revezam: uma por vez a cada vez que a caixa liga.

- `telas/`: imagens da tela 3 (1920x1080, PNG).
- `lista.json`: quais imagens estão valendo e em que ordem (a mesma imagem pode aparecer mais de uma vez). Para trocar, edite esta lista e aumente o número de `versao`.
- `fixa/`: cópia da tela 2 (a fixa, que vai gravada no cartão). Só para registro; mudar aqui não muda as caixas.

As caixas conferem esta lista quando conectam na internet e passam a usar a nova a partir da próxima vez que ligar.

## Atualização dos aplicativos

- `apps.json` e pasta `apps/`: APKs que as caixas baixam e instalam sozinhas quando conectam (só se a versão for maior que a instalada). Instruções em `apps/LEIA-ME.md`.
