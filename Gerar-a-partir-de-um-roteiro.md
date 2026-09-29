# Gerar a partir de um roteiro

Um roteiro é um arquivo em markdown que descreve a aula slide a slide: o layout, o título e o corpo de cada um. É um esqueleto, curto o bastante para discutir a aula antes de escrevê-la, e o comando o transforma na aula:

````markdown
---
unidade: ifusp
disciplina: Física Estatística
aula: 3
data: 2026-10-05
professor: Prof. Renato Vicente
---

# Passeio aleatório | e difusão

## A sintaxe completa

O **cabeçalho**, entre as duas linhas `---`, traz as metas, uma por linha, como `chave: valor`: `unidade`, `data` e `professor` são obrigatórias, e `disciplina`, `aula` e `video` são opcionais. A linha `# Título | segunda linha` é a capa, uma vez só, antes do primeiro slide; o `|` separa a segunda linha, que sai em azul, e o título da aba do navegador é o que vem antes dele.

Cada slide começa com `## layout: título {#id}`, termina no próximo `##` ou no fim do arquivo, e o `|` do título separa a segunda linha, como na capa. O `{#id}` é opcional: sem ele, o id é tirado do título, e repetidos ganham `-2`, `-3`. A capa e o encerramento ficam sem id. Na abertura, `curto="…"` dá o nome curto do bloco no mapa; sem ele, um título que passe do limite é truncado nesse limite, numa fronteira de palavra. `afirmacao` não tem título: o texto do slide é a frase, e o id sai dela.

Linhas seguidas formam um parágrafo, e uma linha em branco separa um parágrafo do seguinte. No começo da linha, estas marcações:

| marcação | vira |
|---|---|
| `>` | o lide |
| `?` | a pergunta da abertura |
| `- ` | uma lista; no encerramento, a síntese |
| `1. ` | uma lista numerada, com qualquer número; no encerramento, a síntese |
| `+ ` logo depois do marcador do item | o item revelado num clique |
| `[destaque: rótulo]`, `[alerta: rótulo]`, `[quadro: rótulo]` | a caixa, com o texto na mesma linha |
| `nota:` | as notas do apresentador; várias se juntam, no fim do slide |
| `fonte:` | a linha de fonte, logo depois do corpo; numa coluna, no fim da coluna |
| `legenda:` | a legenda da figura, do gráfico ou do diagrama logo acima |
| `próxima:` | a próxima aula, no encerramento, depois de "Próxima aula:" |
| `![descrição](caminho)` | a figura, sozinha na linha, com a descrição no `alt` |

E estes blocos, de várias linhas:

- três crases e a linguagem abrem um bloco de **código**, e três crases o fecham; a linguagem é uma das do contrato (`python`, `r`, `sql`, `javascript`, `bash`, `json`, `latex`);
- `grafico` no lugar da linguagem faz um **gráfico**, com o JSON dele dentro; `dot` faz um **diagrama**;
- `$$ … $$`, numa linha ou em várias, ou `\[ … \]`, é a **fórmula em destaque**;
- `:::colunas 6-6` abre as **colunas**, `---` passa para a coluna seguinte e `:::` fecha; a grade é uma das do contrato, com uma coluna para cada parte.

No texto, `\( … \)` é matemática em linha, `**assim**` é negrito e `*assim*` é itálico. Nenhum outro markdown em linha: um `_sublinhado_` ou um link ficam como estão. O roteiro escapa `&`, `<` e `>` do texto; dentro da matemática, só `<` e `&`.

Três coisas o roteiro não exprime, e ficam para o HTML depois de gerado: a **demo**, que precisa do script dela; o **exercício**, com enunciado e resposta; e o quadro numerado. Um `## demo:` no roteiro é recusado com a linha, para ninguém achar que ele saiu.

## De onde vem o roteiro

A skill `aula-usp-gerar` escreve o roteiro a partir de fontes: artigos em PDF, apresentações em PDF, PPTX ou Beamer, e outras aulas do Aula USP. Ela lê as fontes, escreve o roteiro seguindo a rubrica de avaliação acima — título que afirma, uma ideia por slide, cerca de um minuto por slide, crédito em toda figura e dado alheio —, **mostra o roteiro ao professor e espera o "sim"** antes de gerar o HTML. Depois roda `aula-usp roteiro`, completa o que o roteiro não exprime, valida até zero erros, avalia, e aplica as correções que o professor aceitar.

Figura tirada de um artigo entra só com crédito, na `fonte:` ou na legenda, e com a licença do artigo em mente: quando ela não for aberta, o professor precisa saber antes de projetar.

**Sem a linha de comando**, o roteiro continua servindo de plano: o agente mostra o roteiro, espera o "sim", e escreve o HTML direto, slide a slide, seguindo o roteiro e a tabela acima — cada marcação vira o elemento que ela diz.

---
*Esta página vem do [README](https://github.com/renatovicente/lecture-design-system/blob/main/README.md) e do [guia do autor](https://github.com/renatovicente/lecture-design-system/blob/main/guia/). Quando os dois discordarem, vale o repositório.*
