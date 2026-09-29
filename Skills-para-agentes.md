# Skills para agentes

Uma skill é uma pasta com um `SKILL.md`: instruções que o agente carrega sozinho quando o pedido combina com a descrição dela. O Aula USP traz quatro, em `pacotes/skill/`, e cada uma leva dentro tudo o que cita: guia, contrato, exemplos e rubrica. Ela funciona sem este repositório.

| skill | para quê | quando o agente a usa |
|---|---|---|
| `aula-usp` | escrever aulas e slides no Aula USP: o arquivo HTML, os layouts, a matemática, o código e as figuras, e corrigir os achados do validador até dar 0 erros | "faça uma aula sobre…", "escreva um slide de abertura…", "corrija os erros do validador" |
| `aula-usp-avaliar` | julgar a qualidade de uma aula pronta ou de um slide pela rubrica de Naegle e da UCSD, com o relatório em `avaliacao.md`, sem editar a aula | "avalie esta aula", "o slide 5 está bom?", "revise a qualidade dos slides" |
| `aula-usp-corrigir` | corrigir, reescrever ou encurtar um slide específico sem tocar no resto do arquivo, aplicando o pedido do autor, uma sugestão de `avaliacao.md` ou um achado do validador, com a foto de antes e a de depois | "corrija o slide #variancia: o título está longo", "aplique ao slide 5 a sugestão da avaliação" |
| `aula-usp-gerar` | montar uma aula a partir de artigos em PDF, de apresentações antigas (PDF, PPTX, Beamer, outras aulas do Aula USP) ou de um roteiro em markdown: escreve o roteiro, **para e mostra ao autor**, e com o "sim" gera, valida, avalia e corrige, entregando a lista das figuras alheias com a licença de cada uma | "faça uma aula de 50 minutos a partir deste artigo e da minha apresentação em Beamer", "transforme este roteiro em aula" |

**Como usar no Claude Code:**

1. Instale a CLI:

   ```bash
   npm install -g aula-usp
   ```

   As skills chamam `aula-usp validar`, `build`, `avaliar`, `slide` e `roteiro`.
2. Copie as skills para onde o Claude Code as carrega. Pode ser a pasta do projeto, `.claude/skills/`, ou todas as suas pastas, `~/.claude/skills/`:

   ```bash
   mkdir -p ~/.claude/skills
   cp -R pacotes/skill/aula-usp pacotes/skill/aula-usp-avaliar pacotes/skill/aula-usp-corrigir pacotes/skill/aula-usp-gerar ~/.claude/skills/
   ```

   As pastas não vão no pacote do npm, que leva a CLI, o runtime, o modelo, os exemplos e o guia, mas não os pacotes para agentes. Elas estão no repositório público: `git clone https://github.com/renatovicente/lecture-design-system` e copie de `lecture-design-system/pacotes/skill/`.
3. Abra o Claude Code na pasta de trabalho e peça em português, por exemplo: "Faça uma aula de 12 slides sobre passeio aleatório para a graduação, unidade ifusp." Depois: "Avalie a aula em passeio/ para 50 minutos." E, para um slide só: "Na aula em passeio/, corrija o slide #variancia: o título está longo." Não precisa chamar a skill pelo nome: a descrição dela basta para o agente escolher.

**No Codex CLI:** use a mesma pasta `pacotes/skill/aula-usp/`, carregada da forma que a sua versão do Codex aceita skills ou instruções de projeto. O aceite da fase 1 rodou assim, e a forma de carregar é registrada em [`tests/aceite/roteiro.md`](https://github.com/renatovicente/lecture-design-system/blob/main/tests/aceite/roteiro.md).

**Sem terminal:** o claude.ai e o ChatGPT não carregam skills. Para eles existem os pacotes `pacotes/claude/projeto/` (instruções e arquivos de um Projeto) e `pacotes/gpt/gpt-personalizado/` (instruções e conhecimento de um GPT personalizado). Os dois já têm os modos de escrever, de avaliar, de corrigir um slide e de gerar a partir de um roteiro.

---
*Esta página vem do [README](https://github.com/renatovicente/lecture-design-system/blob/main/README.md) e do [guia do autor](https://github.com/renatovicente/lecture-design-system/blob/main/guia/). Quando os dois discordarem, vale o repositório.*
