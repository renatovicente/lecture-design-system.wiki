# claude.ai e ChatGPT

Sem terminal, o claude.ai e o ChatGPT não carregam skills. Para eles existem dois pacotes prontos no repositório, com as instruções e os arquivos de conhecimento. A aula que eles escrevem traz a tag do runtime, e abre direto no navegador pelo jsDelivr.

## claude.ai: um Projeto

O pacote é [`pacotes/claude/projeto/`](https://github.com/renatovicente/lecture-design-system/blob/main/pacotes/claude/projeto).

1. Em claude.ai, crie um **Projeto**.
2. Nas **instruções do Projeto**, cole o conteúdo de `instrucoes.md`.
3. Nos **arquivos do Projeto**, suba tudo de `conhecimento/`: o guia inteiro num arquivo, o modelo, as duas aulas-exemplo, o contrato e os decks do espécime.
4. Numa conversa do Projeto, peça a aula como **artifact**, bloco por bloco.
5. No artifact, tecle **V** para abrir o painel do validador. Copie a lista e cole na conversa, e repita até zero erros.
6. Peça o arquivo e salve como `.html`. Para projetar, abra no Chrome e aperte **F**.

As instruções também têm os modos **avaliar**, **corrigir um slide** e **gerar a partir de um roteiro**. Sem terminal, o agente mede à mão pela mesma rubrica.

**Estado do aceite:** uma rodada foi feita. O artifact carregou a aula inteira, e o painel acusou só um transbordo de 1 px na capa, que fora do claude.ai não aparecia. A versão 1.0.1 deu folga a esse ponto, e a rodada nova ainda não foi feita. Detalhes em [`guia/72-artifact-claude.md`](https://github.com/renatovicente/lecture-design-system/blob/main/guia/72-artifact-claude.md).

## ChatGPT: um GPT personalizado

O pacote é [`pacotes/gpt/gpt-personalizado/`](https://github.com/renatovicente/lecture-design-system/blob/main/pacotes/gpt/gpt-personalizado).

1. Crie um **GPT personalizado**.
2. Em **Instruções**, cole `instrucoes.txt`, que cabe no teto de 8.000 caracteres.
3. Em **Conhecimento**, suba os arquivos de `conhecimento/`.
4. Em **Iniciadores de conversa**, use as frases de `iniciadores.txt`.
5. Peça a aula, e depois peça o arquivo **num único bloco de código**, do `<!DOCTYPE html>` ao `</html>`, sem cortes.
6. Cole num editor de texto simples e salve como `.html`. Confira que o nome não virou `.html.txt`.
7. Abra no navegador, tecle **V**, e leve a lista de achados de volta para a conversa.

**Estado do aceite:** ainda não foi feito no ChatGPT. O que o guia diz sobre ele é desenho, não relato de teste. Detalhes em [`guia/73-chatgpt.md`](https://github.com/renatovicente/lecture-design-system/blob/main/guia/73-chatgpt.md).

## A mesma regra nos dois

Peça **bloco a bloco** e feche cada um em zero erros. O modelo aprende a forma nas primeiras correções, e os blocos seguintes chegam limpos. Quando ele começar a inventar marcação, mande-o consultar o guia: ele tem os arquivos, mas não tudo na memória.
