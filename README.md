# Do Figma ao código com o Claude: um guia para criar o seu design system

🇧🇷 Português | 🇺🇸 [English](en/README.md)

[![Licença: CC BY 4.0](https://img.shields.io/badge/licen%C3%A7a-CC%20BY%204.0-blue)](LICENSE)

Este guia mostra, passo a passo, como criar um design system completo com a ajuda do Claude:

- tokens;
- componentes;
- telas;
- código;
- catálogo publicado;
- artes para redes sociais;
- uma skill que ensina outras pessoas (e outras IAs) a construir no mesmo padrão.

Os componentes se apoiam na [Base UI](https://base-ui.com), uma biblioteca aberta e acessível usada como fundação de estrutura e comportamento. O visual é todo seu.

Tudo aqui saiu de um projeto real, feito em pouco mais de dez dias por uma pessoa de design conversando com o Claude. Contamos o caminho que deu certo, as decisões que tomamos, os erros que custaram tempo e os pedidos que funcionaram. Assim você pode repetir com o seu projeto.

## Para quem é

Para qualquer pessoa que queira um design system de verdade, mesmo sem nunca ter feito um:

- **Design:** você vai conseguir levar o que desenha no Figma até o código, sem depender de alguém para cada passo.
- **Produto:** você vai entender as etapas, o que cada uma entrega e onde estão os riscos.
- **Desenvolvimento:** você vai ver como organizar o repositório, os tokens, os componentes e a revisão automática.
- **Quem nunca mexeu com nada disso:** cada termo novo é explicado na primeira vez que aparece, e o [glossário](anexos/glossario.md) reúne todos.

Não precisa saber programar. Você precisa saber explicar o que quer e revisar o que recebe. O Claude escreve o código, e você decide.

## Como ler

Os capítulos seguem a ordem em que o trabalho acontece. Cada um tem:

- **O que você vai ter no fim:** o resultado do capítulo.
- **Por que essa etapa existe:** o problema que ela resolve.
- **Passo a passo:** o que fazer, na ordem.
- **Pedidos de exemplo:** textos para colar no Claude e adaptar ao seu projeto.
- **Cuidados:** o que deu errado com a gente e como evitar.

Se você tem pressa, leia o capítulo 1 e o 11 primeiro. Eles dizem o que planejar e o que não repetir.

## Sumário

| | Capítulo | O que você aprende |
|---|---|---|
| 0 | [Antes de começar](capitulos/00-antes-de-comecar.md) | Ferramentas, contas e como conversar com o Claude |
| 1 | [Planejar o design system](capitulos/01-planejar.md) | As decisões de base, a fundação dos componentes (Base UI) e as regras que guiam todo o resto |
| 2 | [A fundação no Figma](capitulos/02-fundacao-no-figma.md) | Variables (tokens), temas e biblioteca de ícones |
| 3 | [Componentes no Figma](capitulos/03-componentes-no-figma.md) | Partir da Base UI, variantes, estados, acessibilidade e a documentação de cada componente |
| 4 | [Telas e protótipo](capitulos/04-telas-e-prototipo.md) | Montar as telas só com componentes, casos de erro e o protótipo navegável |
| 5 | [Do Figma ao código](capitulos/05-do-figma-ao-codigo.md) | O repositório, os tokens em código e os componentes |
| 6 | [Catálogo com Storybook e Chromatic](capitulos/06-storybook-e-chromatic.md) | Publicar os componentes e revisar o visual a cada mudança |
| 7 | [As telas em código](capitulos/07-telas-em-codigo.md) | Construir as páginas reais em lotes pequenos |
| 8 | [Artes para redes sociais](capitulos/08-redes-sociais.md) | Posts, capas e imagens de compartilhamento geradas pelo código |
| 9 | [Uma skill para o Claude](capitulos/09-skill-do-claude.md) | Ensinar o Claude a construir no seu padrão, para qualquer pessoa |
| 10 | [Publicar e compartilhar](capitulos/10-publicar-e-compartilhar.md) | Versão 1.0, revisão automática e a chegada do time |
| 11 | [Lições aprendidas](capitulos/11-licoes-aprendidas.md) | O que faríamos igual e o que faríamos diferente |

**Anexos**

- [Pedidos prontos](anexos/pedidos-prontos.md): os pedidos de todos os capítulos, num lugar só.
- [Glossário](anexos/glossario.md): os termos do guia, em linguagem simples.
- [Checklist](anexos/checklist.md): uma lista para acompanhar o seu projeto do começo ao fim.

## O que o projeto de referência entregou

Para ter ideia do tamanho:

- algumas centenas de variables no Figma, com temas claro e escuro e temas de datas comemorativas (Natal, Halloween e Ano Novo);
- uma biblioteca de ícones única, organizada por categoria;
- 46 componentes em código, cada um com documentação, exemplos e testes visuais;
- cerca de 70 páginas de site, em desktop e celular;
- artes para 7 formatos de redes sociais, exportadas em PNG com um comando;
- uma skill que permite a qualquer pessoa do time pedir uma tela nova em português e receber no padrão.

Você não precisa chegar a tudo isso. O guia funciona para um design system com cinco componentes ou com cinquenta.

## Licença

Este guia está sob a licença [Creative Commons Atribuição 4.0 (CC BY 4.0)](LICENSE). Você pode ler, copiar, compartilhar, traduzir e adaptar, inclusive para uso comercial, desde que dê o crédito e indique este repositório.

Os pedidos de exemplo e os trechos de código podem ser copiados para o seu projeto sem precisar dar crédito.

## Contribuir

Achou algo confuso, desatualizado ou que funcionou diferente com você? Abra uma issue ou um pull request. O guia melhora com quem o usa.
