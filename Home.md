# Aula USP

Design system de aulas em HTML para a USP, pensado para ser escrito por um agente (Claude, GPT, Codex) e conferido por um validador, e não diagramado à mão. Feito para o IME-USP e o IFUSP, com a identidade visual da USP.

Uma aula é **um arquivo HTML**. O autor, ou o agente, escreve `<section data-layout="conteudo">` com texto, matemática e código. O sistema monta o slide, o motor navega, e o validador acusa o que fugiu do contrato, no terminal e num painel dentro da própria aula.

- **Pacote:** [`aula-usp` no npm](https://www.npmjs.com/package/aula-usp).
- **Instalação:** `npm install -g aula-usp`.
- **Runtime:** servido pelo jsDelivr, com versão exata e hash de integridade.
- **Código e guia completo:** [o repositório](https://github.com/renatovicente/lecture-design-system/blob/main/README.md).

## Por onde começar

| quero… | página |
|---|---|
| fazer a primeira aula em seis passos | [Guia rápido](Guia-rápido) |
| instalar e conhecer os comandos | [Comandos](Comandos) |
| entender layouts, componentes e o guia do autor | [Escrever uma aula](Escrever-uma-aula) |
| usar com Claude Code ou Codex | [Skills para agentes](Skills-para-agentes) |
| usar no claude.ai ou no ChatGPT, sem terminal | [claude.ai e ChatGPT](claude.ai-e-ChatGPT) |
| saber se a aula está boa, e não só certa | [Avaliar a qualidade](Avaliar-a-qualidade) |
| corrigir um slide sem mexer no resto | [Corrigir um slide](Corrigir-um-slide) |
| montar a aula a partir de artigos ou de um roteiro | [Gerar a partir de um roteiro](Gerar-a-partir-de-um-roteiro) |
| gravar com a minha câmera no canto do slide | [Canto do vídeo](Canto-do-vídeo) |
| trocar ou acrescentar o logo da capa | [Logos da capa](Logos-da-capa) |
| resolver um problema | [Problemas comuns](Problemas-comuns) |
| desenvolver o sistema | [Desenvolvimento](Desenvolvimento) |

## Em uma frase, cada peça

- **O contrato** (`contrato/contrato.json`) diz o que é permitido: 7 layouts, vocabulário fechado de HTML e SVG, TeX permitido, 7 linguagens de código, 34 limites e 65 regras.
- **O validador** executa o contrato: no terminal (`aula-usp validar`), no painel da aula (tecla V) e dentro do `build`.
- **O `build`** gera um HTML autocontido, que abre sem internet, e o PDF.
- **As skills** `aula-usp`, `aula-usp-avaliar`, `aula-usp-corrigir` e `aula-usp-gerar` ensinam um agente a escrever, julgar, corrigir e gerar aulas.

Licença: MIT para o código. As marcas institucionais e as fontes têm licença própria ([LICENSE](https://github.com/renatovicente/lecture-design-system/blob/main/LICENSE)).
