# 5 · Do Figma ao código

**O que você vai ter no fim:** um repositório no GitHub com os tokens gerados a partir do Figma, os ícones e os componentes em código, e um roteiro com as etapas do projeto.

## Por que essa etapa existe

Até aqui o design system existe só como desenho. No código, ele vira algo que o produto usa de verdade. E com o Figma bem organizado, o Claude consegue ler cada componente e sua documentação e escrever o código equivalente.

## Conceitos rápidos

- **Repositório:** a pasta do projeto, com todo o histórico de mudanças, guardada no GitHub.
- **Branch:** uma cópia de trabalho do projeto onde você faz uma mudança sem afetar a versão principal (`main`).
- **Commit:** um "salvar" com descrição do que mudou.
- **Pull request (PR):** o pedido para juntar uma branch na `main`. É onde a mudança é revisada antes de entrar.
- **Merge:** juntar a branch aprovada na `main`.

Você não precisa digitar esses comandos. Peça ao Claude ("abra um PR", "pode fazer o merge"), e ele faz.

## Passo a passo

### 1. Crie o repositório e o roteiro

Crie um repositório vazio no GitHub, privado de início, e passe o link ao Claude. Antes de escrever código, peça um **roteiro em etapas**: o que vem primeiro, o que cada etapa entrega e como saber que terminou. O nosso ficou assim:

| Etapa | Entrega |
|---|---|
| 1 · Base | Estrutura de pastas, regras, documentação inicial |
| 2 · Tokens | Variables do Figma viram CSS |
| 3 · Ícones | Biblioteca de ícones em código |
| 4 · Componentes | Os componentes em código, em lotes |
| 5 · Catálogo | Storybook publicado com revisão visual |
| 6 · Telas | As páginas do site |
| 7 · Redes sociais e skill | Artes exportáveis e a skill do Claude |

O roteiro fica num arquivo do repositório (`docs/roadmap.md`) e é atualizado a cada etapa concluída. É ele que permite parar e voltar dias depois sem se perder.

### 2. Organize as pastas

A estrutura que usamos, num repositório só:

```
packages/ds/        o design system: tokens, estilos, componentes, ícones e catálogo
apps/site/          as telas do site, montadas só com o design system
apps/social/        as artes de redes sociais
docs/               roteiro e decisões
CLAUDE.md           as regras do projeto
```

O design system fica separado do site. Assim ele continua genérico e pode ser usado em outros produtos.

### 3. Leve os tokens do Figma para o código

Os tokens viram **arquivos JSON neutros** (sem depender de plataforma). Um script lê esses arquivos e **gera** o CSS com as variáveis, por exemplo `--ds-color-text-primary`.

A regra importante é esta: **o CSS de tokens é gerado, nunca editado à mão.** Se uma cor muda, muda no Figma, depois no JSON, e você roda o comando de novo.

Os componentes, no CSS, só usam `var(--ds-…)`. Nunca uma cor ou medida solta.

### 4. Leve os ícones

Um script transforma os ícones (os da biblioteca e os exclusivos) num formato que os componentes carregam por nome, como `<ds-icon name="search">`.

### 5. Construa os componentes em lotes

Na mesma ordem do Figma, um lote por vez, cada lote num PR. Para cada componente, o Claude:

1. lê o componente e o card de documentação no Figma;
2. escreve o código como Web Component (`<ds-button>`, `<ds-field>`…);
3. cria o exemplo no catálogo (capítulo 6);
4. escreve um README em português.

Aqui a fundação escolhida no capítulo 1 rende de novo. Como os componentes do Figma já seguiam a anatomia e os estados da [Base UI](https://base-ui.com), o código reproduz a mesma estrutura:

- as partes do componente têm os mesmos nomes;
- os estados viram atributos que o CSS usa (por exemplo, `data-open` ou `data-disabled`);
- o teclado, o foco e os anúncios para leitor de tela seguem o que a documentação dela descreve.

Para cada componente, o Claude lê três fontes: o card de documentação no Figma (visual), os tokens (valores) e a página na Base UI (comportamento). O README de cada componente aponta a referência usada, para quem for manter saber de onde veio cada decisão.

### 6. Revise no navegador

A cada lote, abra o catálogo ou a página e teste:

- clique, teclado (Tab, Enter, Esc, setas);
- tema claro e escuro;
- tamanho de celular.

Encontramos vários problemas assim: um ícone que não aparecia num campo, um separador vertical invisível e uma forma de canto que não era aplicada num diálogo.

### 7. Trabalhe sempre por PR

Toda mudança segue o mesmo fluxo:

1. o Claude cria uma branch;
2. faz a mudança e confere;
3. você revisa;
4. ele abre o PR;
5. você aprova;
6. ele faz o merge.

Nada vai direto para a `main`. O histórico de PRs vira a história do projeto.

## Pedidos de exemplo

```
Criei o repositório [link]. Antes de escrever código, monte um roteiro
em etapas para levar o design system do Figma para o código: o que
cada etapa entrega e como saber que terminou. Salve em docs/roadmap.md.
```

```
Vamos começar os tokens. Leia as variables do Figma, crie os arquivos
JSON e um script que gera o CSS. O CSS gerado não deve ser editado
à mão. Abra um PR quando terminar.
```

```
Siga para o próximo lote de componentes do roteiro. Para cada um:
leia o card "Doc —" no Figma e a página do componente na Base UI,
escreva o Web Component com a mesma anatomia e o mesmo comportamento
de teclado, o exemplo no catálogo e o README em português. Teste
teclado e os dois temas.
```

## Cuidados

- **Um PR por lote, não um PR gigante.** PRs pequenos são fáceis de revisar e de desfazer.
- **Confira antes do merge.** Pergunte "o código já segue esse padrão?" antes de aprovar. O Claude confere e diz o que falta.
- **Quando a Base UI lançar algo novo,** avalie antes de adotar. Ao ver um campo de senha e uma lista de seleção novos na Base UI, pedimos ao Claude para comparar com o que tínhamos. Incorporamos o campo de senha e deixamos a lista para quando uma tela precisasse.

---

[← Telas e protótipo](04-telas-e-prototipo.md) · [Próximo: Catálogo com Storybook e Chromatic →](06-storybook-e-chromatic.md)
