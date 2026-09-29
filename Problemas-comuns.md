# Problemas comuns

## A aula abre "crua", sem cor e sem grade

O runtime não carregou. As causas mais comuns:
- **Sem internet.** A tag busca o runtime no jsDelivr. Para trabalhar sem rede, use `aula-usp servir minha-aula`, que serve o runtime local, ou o HTML de `minha-aula/dist/` depois do `build`, que leva tudo dentro.
- **A tag foi alterada.** O `<script>` do `<head>` precisa chegar exatamente como o modelo o escreveu, com endereço, versão e `integrity`. Um hash trocado faz o navegador recusar o script. É comum quando um modelo de chat "arruma" o HTML.

A aula nunca some: sem runtime, o texto de todos os slides continua na tela.

## O painel do validador (tecla V) acusa algo que o terminal não acusa

As regras de **composição** medem o slide desenhado, e o desenho depende do navegador e do ambiente. No artifact do claude.ai já apareceu um transbordo de 1 px que o Chrome local não mostrava. Rode `aula-usp validar`, que usa o Chrome, e compare. Se só o ambiente acusar, e por 1 ou 2 px, registre numa issue.

## `aula-usp: comando não encontrado`

O diretório global do npm não está no PATH. Use `npx aula-usp …`, que funciona sem instalar global, ou ajuste o PATH para incluir `$(npm prefix -g)/bin`.

## `aula-usp validar` avisa que pulou a composição

Falta o Google Chrome. O `playwright-core` usa o Chrome instalado e não baixa navegador. Instale o Chrome, ou aponte `CHROME_PATH` para o executável. Sem Chrome, `validar` e `build` rodam, mas sem as regras de composição e sem o PDF.

## O canto do vídeo não bate com a câmera no OBS

- **A tela é 16:10,** como a de muitos Macs. O slide fica com faixas, e as coordenadas da tabela deixam de valer. Recorte as faixas na captura de janela até o slide encostar nas quatro bordas do OBS.
- **A resolução base do OBS** precisa ser a da tabela da página [Canto do vídeo](Canto-do-vídeo).

## Figura de artigo na aula

Toda figura alheia pede crédito, numa linha `fonte:` ou na legenda. O critério `credito` da avaliação cobra isso. Quando a licença do artigo não for aberta, projetar em sala pode ser aceitável, e publicar a aula talvez não; confira antes de distribuir.

## Para quem publica o pacote (manutenção)

- **`npm publish` dá 404 no `PUT`:** o login expirou. Rode `npm login` e publique de novo.
- **A confirmação de dois fatores pela web expira depressa.** Aprove logo que o npm mostrar o link.
- **A CDN responde 404 logo depois de publicar:** o jsDelivr guarda uma resposta 404 por até 10 minutos. Não consulte os arquivos antes de a versão aparecer no registro e de a API do jsDelivr listar os arquivos dela.
