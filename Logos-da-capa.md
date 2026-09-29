# Logos da capa

A capa e o encerramento trazem a assinatura da USP e um segundo logo, escolhido pela meta `unidade`:

| `unidade` | logo |
|---|---|
| `ime` | Instituto de Matemática, Estatística e Ciência da Computação: assinatura conjunta IME+USP, preta |
| `ifusp` | Instituto de Física, preto |
| `acs` | Agentic Complex Systems, preto |
| `ciaam` | Centro de Inteligência Artificial e Aprendizado de Máquina: a inscrição "CIAAM" em azul, a única exceção à regra dos logos pretos (spec 4.5) |

**Para acrescentar outro logo** (um centro, um grupo, outra unidade), num clone deste repositório:

1. Ponha o arquivo oficial em `assets/marcas/`: SVG de preferência, ou PNG com resolução folgada, recortado na caixa de tinta e sem nenhuma outra alteração.
2. Acrescente a entrada em [`assets/marcas/unidades.json`](https://github.com/renatovicente/lecture-design-system/blob/main/assets/marcas/unidades.json). A chave é o valor da meta `unidade`. Os campos são:
   - `nome`, por extenso, que vira o texto alternativo;
   - `arquivo`;
   - `integraUSP`, verdadeiro só se o logo já traz a assinatura da USP;
   - `altura`, `protecao` e `alturaMinima`, em px, tirados do manual de identidade visual quando houver.
3. Registre a origem e as medidas em [`assets/marcas/README.md`](https://github.com/renatovicente/lecture-design-system/blob/main/assets/marcas/README.md). Acrescente o logo ao `import` de [`montar/dist.js`](https://github.com/renatovicente/lecture-design-system/blob/main/montar/dist.js), que embute os logos no runtime, e à lista de [`tests/unit/marcas.test.mjs`](https://github.com/renatovicente/lecture-design-system/blob/main/tests/unit/marcas.test.mjs). Um logo que não seja preto precisa de exceção nomeada na spec 4.5.
4. Rode `aula-usp dist`, `aula-usp pacotes`, `npm test` e `npm run test:integracao`, e publique uma versão nova. A tag das aulas aponta para uma versão exata da CDN, então o logo só aparece para quem usar essa versão ou uma posterior.

---
*Esta página vem do [README](https://github.com/renatovicente/lecture-design-system/blob/main/README.md) e do [guia do autor](https://github.com/renatovicente/lecture-design-system/blob/main/guia/). Quando os dois discordarem, vale o repositório.*
