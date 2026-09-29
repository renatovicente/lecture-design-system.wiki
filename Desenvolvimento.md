# Desenvolvimento

Para quem mexe no sistema, e não nas aulas. A referência é o [`AGENTS.md`](https://github.com/renatovicente/lecture-design-system/blob/main/AGENTS.md), e a autoridade é a [spec do sistema](https://github.com/renatovicente/lecture-design-system/blob/main/docs/superpowers/specs/2026-09-14-aula-usp-design.md), mais a [spec de avaliar, corrigir e gerar](https://github.com/renatovicente/lecture-design-system/blob/main/docs/superpowers/specs/2026-09-28-aula-usp-skills-design.md).

## Rodar aqui

Precisa de Node 20.6 ou mais novo e do Google Chrome:

```bash
git clone https://github.com/renatovicente/lecture-design-system
cd lecture-design-system
npm install
npm test
npm run test:integracao
```

Não há CI: quem roda os testes antes de commitar é quem commita.

## Três regras que o projeto aprendeu caro

- **A fronteira do Node.** `montar/`, `motor/`, `componentes/`, `validador/` e `avaliador/` rodam no navegador e não importam `node:`. Só `bin/` e `build/` são Node.
- **O contrato é dado.** Limites, regras e rubrica moram em JSON; o código só os executa. Mudar um limite é editar um número.
- **O gerado é regerado, não editado.** `dist/`, `pacotes/`, os tokens e partes do guia são gerados e versionados, cada um com uma guarda. Ao mexer na fonte, rode `aula-usp dist` e `aula-usp pacotes` e commite o resultado junto. Uma guarda de "regerar e comparar" não prova nada sobre o gerador: por isso cada uma vem com uma guarda de propriedade.

## Processo

Cada marco tem spec, plano em [`docs/superpowers/plans/`](https://github.com/renatovicente/lecture-design-system/blob/main/docs/superpowers/plans), execução tarefa a tarefa com revisão, e revisão final em [`docs/superpowers/revisoes/`](https://github.com/renatovicente/lecture-design-system/blob/main/docs/superpowers/revisoes). Mensagens de commit em português, sem afirmar mais do que a evidência sustenta.

## Versões

| versão | o que trouxe |
|---|---|
| 1.0.0 | o sistema completo: layouts, componentes, gráficos, diagramas, demos, validador, build com PDF, pacotes para agentes |
| 1.0.1 | o canto do vídeo, o logo do CIAAM, as metas `disciplina` e `aula` opcionais, e a folga na capa |
| 1.0.2 | o guia rápido no README |
| 1.1.0 | avaliar: a rubrica e `aula-usp avaliar` |
| 1.2.0 | corrigir: `aula-usp slide` e `validar --slide` |
| 1.3.0 | gerar: `aula-usp roteiro` e a skill de gerar |

Cada versão publicada teve os 13 arquivos da CDN conferidos contra os hashes do manifesto, e o espécime aberto num Chrome direto do jsDelivr.
