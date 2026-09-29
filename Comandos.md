# Comandos da CLI

A CLI se instala pelo npm, de um destes dois jeitos:

```bash
npm install -g aula-usp
npx aula-usp novo minha-aula --unidade ime
```

O pacote leva a CLI, o runtime de `dist/`, o modelo, a aula-exemplo e o guia do autor, e só as dependências de produção. A tag do runtime vem pronta no modelo: `aula-usp novo` a copia como está, com a versão e o `integrity` do pacote instalado.

`aula-usp dist` e `aula-usp pacotes` são manutenção do sistema e só rodam num clone deste repositório: no pacote instalado os dois recusam com saída 2 e dizem isso.

Num clone deste repositório, `npm link` põe `aula-usp` no PATH.

```bash
aula-usp novo <pasta> --unidade ime
```

Copia `modelos/aula/` para uma pasta nova, preenchendo as duas metas que o comando sabe: `unidade`, da opção, e `data`, de hoje. As outras três — `disciplina`, `aula` e `professor` — ficam com o texto de exemplo do modelo (as duas primeiras são opcionais desde a 1.0.1: apagadas, a capa e o rodapé ficam sem a linha da disciplina), de propósito: um valor inventado para `professor` seria pior que um lugar visivelmente vazio. A unidade tem de ser uma chave de [`assets/marcas/unidades.json`](https://github.com/renatovicente/lecture-design-system/blob/main/assets/marcas/unidades.json) — com outra, o comando sai dizendo quais existem —, e uma pasta que já tenha conteúdo não é sobrescrita.

```bash
aula-usp servir <pasta> [--porta 8765]
```

Serve a aula com o runtime local e abre o modo navegador. É como se escreve uma aula: salvar o arquivo e recarregar.

```bash
aula-usp validar <pasta> [--slide <id|n>] [--json]
```

Roda as regras estáticas e de carga e, havendo Chrome, as de composição. Saída 0 sem erros, 1 com erros de validação, 2 com falha de ambiente. Falta de Chrome não é falha: vira aviso e pula a composição. Com `--slide`, valida a aula inteira, mas relata só os achados daquele slide, conta numa última linha os que ficaram de fora, e sai com 1 só se houver erro nele.

```
AVISO · slide 3 #uma-ideia · estrutura.notas-ausentes · slide de layout "conteudo" sem notas do apresentador. Acrescente <aside class="notas"> com o que dizer neste slide.
ERRO · slide 3 #uma-ideia · limites.titulo · título com 80 caracteres num segmento (máx. 50). Corte o título ou divida o conteúdo em dois slides.
    Um título que é longo demais para caber em uma linha só do slide e segue adiante
Validador Aula USP: 1 erro, 1 aviso
```

`--json` dá a mesma lista como objetos, para um agente consumir.

```bash
aula-usp build <pasta> [--sem-pdf]
```

Constrói a aula: valida, monta, pré-renderiza, embute tudo num HTML autocontido e gera o PDF. Escreve só em `<pasta>/dist/`.

```bash
aula-usp avaliar <pasta> [--slide <id|n>] [--minutos N] [--fotos <dir>] [--json]
```

Julga uma aula já válida pelas boas práticas de Naegle (2021) e da UCSD, com a rubrica de [`avaliador/rubrica.json`](https://github.com/renatovicente/lecture-design-system/blob/main/avaliador/rubrica.json): título que é rótulo e não conclusão, slide com elementos, itens ou palavras demais, lista sem revelação, aula só de texto, figura sem crédito e, com `--minutos`, slides demais para o tempo. Dá só `ALERTA` e `CONSELHO`, nunca erro, e sai com 0 com ou sem alertas; uma aula com erro de validação não é avaliada ("valide primeiro"). `--slide` avalia um slide só, pelo id ou pela posição. `--fotos <dir>` grava um PNG de 1280 × 720 por slide, com os passos revelados, e um `indice.json`, para um agente julgar o que não se mede; é a única opção que precisa do Chrome, e sem ele sai com 2.

```
ALERTA · slide 5 #desvio · titulo-rotulo (N3) · o título "Desvio típico" é rótulo, não conclusão (2 palavras, sem afirmar nada). Troque o rótulo por uma frase que diga a conclusão do slide: não "Resultados", mas o que os resultados mostram.
    <h2>Desvio típico</h2>
Avaliação Aula USP: 1 alerta, 0 conselhos
  titulo-rotulo (N3) · 1 alerta, 0 conselhos
  …
```

```bash
aula-usp slide <pasta> <id|n>
aula-usp slide <pasta> <id|n> --substituir <arquivo> [--dividir] [--forcar]
```

Corrige um slide sem tocar no resto do arquivo. Sem opção, imprime o fonte daquela `section`, byte a byte, pelo id ou pela posição (de 1 a N, a mesma numeração de `validar` e `avaliar`). Com `--substituir`, troca só aquela `section` pela do arquivo, que tem de ter exatamente uma, com o mesmo id; fora dela, a aula fica idêntica byte a byte, e a escrita é atômica. `--forcar` aceita um id diferente, e `--dividir` aceita duas `section`s no arquivo, a segunda com um id novo, para partir um slide em dois. Um alvo que não existe, um arquivo com zero ou três `section`s ou um id trocado sem `--forcar` saem com 1, sem mexer na aula. O comando não valida: depois dele, rode `validar --slide`.

```bash
aula-usp roteiro <arquivo.md> <pasta> [--substituir]
```

Converte um roteiro em markdown, slide a slide, em `<pasta>/index.html`, com a tag do runtime do modelo, copia para `<pasta>/img/` as figuras citadas pelo caminho relativo ao roteiro e roda `validar`, cujo código de saída é o do comando. A conversão é determinística: o mesmo roteiro dá os mesmos bytes. Um erro de roteiro — um layout que não existe, uma marcação desconhecida, uma figura que não está lá — sai com 1, uma linha por erro, com o arquivo e a linha, e nada é escrito. Uma pasta que já tem `index.html` é recusada com 2, salvo com `--substituir`, que troca o `index.html` e as figuras e deixa o resto da pasta como está. O que o roteiro não exprime (demos, exercícios) se escreve depois no HTML.

```bash
aula-usp dist
aula-usp pacotes
```

Os dois últimos são manutenção do sistema, não de uma aula: `dist` regenera [`validador/cobertura.json`](https://github.com/renatovicente/lecture-design-system/blob/main/validador/cobertura.json) e os 14 arquivos versionados de `dist/`; `pacotes` fixa a tag do runtime, gera o guia e monta `pacotes/`, nessa ordem, conferindo os limites da spec 11.1.

---
*Esta página vem do [README](https://github.com/renatovicente/lecture-design-system/blob/main/README.md) e do [guia do autor](https://github.com/renatovicente/lecture-design-system/blob/main/guia/). Quando os dois discordarem, vale o repositório.*
