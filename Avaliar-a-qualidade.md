# Avaliar a qualidade

Validar diz se a aula **está certa**; avaliar diz se ela **está boa**. A avaliação segue duas fontes: as dez regras de K. M. Naegle, "Ten simple rules for effective presentation slides" (*PLOS Comput Biol*, 2021), citadas como N1 a N10, e as recomendações de design de apresentação da UC San Diego (U). Quando as duas discordam, Naegle decide o alerta, e a UCSD, mais estrita, só dá conselho. A rubrica inteira é dado, em [`avaliador/rubrica.json`](https://github.com/renatovicente/lecture-design-system/blob/main/avaliador/rubrica.json).

**O que se mede,** com `aula-usp avaliar`:

| critério | o que acusa | nível |
|---|---|---|
| `titulo-rotulo` (N3) | título que é rótulo ("Resultados", "Introdução") e não afirma a conclusão | alerta |
| `elementos` (N7) | mais de 6 blocos no slide | alerta |
| `so-texto` (N6) | mais da metade dos slides de conteúdo, figura e demo sem figura, gráfico, diagrama, demo, fórmula ou código | alerta |
| `tempo` (N2) | com `--minutos N`, mais slides do que cabem a cerca de 1 minuto cada | alerta |
| `palavras-slide` (N4, N7) | mais de 60 palavras no corpo | conselho |
| `itens` (U) | lista com mais de 4 itens | conselho |
| `revelacao` (U) | lista com mais de 3 itens sem revelação passo a passo | conselho |
| `paineis` (N6) | mais de uma figura no slide | conselho |
| `credito` (N5) | imagem ou gráfico com dados sem linha de fonte nem legenda que diga a origem | conselho |

**O que se julga,** olhando cada slide: a skill `aula-usp-avaliar` faz isso a partir das fotos de `--fotos`. Ela pergunta se o slide:
- tem uma ideia só (N1);
- tem um título que afirma a conclusão que o corpo sustenta (N3);
- tem só o essencial (N4);
- tem um gráfico que leva a mensagem (N6);
- passa a mensagem a quem se distraiu (N8);
- repete no texto o que a imagem já diz (U);
- tem imagem decorativa (U);
- flui a partir do slide anterior (N9).

**Como usar:**
- **No terminal:** rode `aula-usp avaliar minha-aula --minutos 50`. Ele nunca dá erro nem bloqueia o `build`, e uma aula com erro de validação não é avaliada.
- **Com o Claude Code ou o Codex:** instale o pacote `pacotes/skill/aula-usp-avaliar/` e peça "avalie a aula em minha-aula". A skill junta o que se mede e o que se julga em `minha-aula/avaliacao.md`, com uma tabela por slide (critério, nível, evidência e sugestão), e não edita a aula.
- **No claude.ai e no ChatGPT:** as instruções dos pacotes `claude/projeto` e `gpt/gpt-personalizado` têm um modo "avaliar". Sem terminal, o agente mede à mão pela mesma rubrica.

## Como ler um alerta

Um alerta é um convite a olhar o slide de novo, não uma ordem. Três cuidados:

- **Não corte conteúdo para calar a métrica.** Uma derivação passo a passo pode ter mais palavras que o conselho e continuar certa; o que o critério pergunta é se cada palavra precisa estar na tela, ou se parte dela é fala.
- **Os critérios medidos não enxergam o sentido.** Um título de três palavras pode ser só um rótulo mais comprido, e a lista de rótulos genéricos não é exaustiva: por isso existe o critério julgado `titulo-conclusao`, ao lado do medido.
- **`so-texto` conta só os slides de conteúdo.** Uma aula que põe as figuras em slides de figura, e o texto nos de conteúdo, pode receber o alerta tendo imagem de sobra — e a matemática em linha também não conta como figura. Leia o alerta com a aula inteira na cabeça.

A avaliação não muda a aula. O que fazer com cada achado é do autor.

---
*Esta página vem do [README](https://github.com/renatovicente/lecture-design-system/blob/main/README.md) e do [guia do autor](https://github.com/renatovicente/lecture-design-system/blob/main/guia/). Quando os dois discordarem, vale o repositório.*
