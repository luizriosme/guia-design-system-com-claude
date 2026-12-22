# 0 · Antes de começar

**O que você vai ter no fim:** as ferramentas instaladas, as contas criadas e um jeito de conversar com o Claude que funciona.

## O que é um design system, em uma frase

É o conjunto de peças, regras e documentação que faz tudo num produto parecer da mesma família. As peças são os botões, os campos e os cards. As regras dizem que cores, espaçamentos e fontes usar. Em vez de redesenhar um botão em cada tela, todo mundo usa o mesmo botão, e quando ele muda, muda em todo lugar.

## As ferramentas

| Ferramenta | Para que serve | Precisa pagar? |
|---|---|---|
| **Claude**, com o **Claude Code** | Conversar, planejar, criar no Figma e escrever o código | Precisa de um plano pago do Claude |
| **Base UI** | A fundação dos componentes: anatomia, estados, teclado e acessibilidade de cada um. Usada como referência, lendo a documentação | Gratuita e aberta |
| **Figma** | Desenhar as variables, os componentes e as telas | Dá para começar no gratuito. Alguns recursos de variables (como vários modos de tema) podem pedir plano pago: confira antes |
| **GitHub** | Guardar o código, o histórico e as revisões | Gratuito para repositórios privados e públicos |
| **Node.js** | Rodar os scripts do projeto no seu computador | Gratuito |
| **Chromatic** | Publicar o catálogo de componentes e comparar o visual a cada mudança | Tem plano gratuito com limite de capturas por mês |
| **Google Chrome** | Ver o site e exportar as artes em PNG | Gratuito |

### O Claude Code

O Claude Code é o Claude trabalhando direto no seu computador. Ele lê e escreve arquivos, roda comandos e usa conectores. Dá para usar no app do Claude para desktop (aba Code), no terminal ou dentro de um editor de código.

Para quem nunca usou um terminal, o app para desktop é o caminho mais fácil. Você conversa como num chat, e ele mostra o que está fazendo.

### Ligar o Figma ao Claude

O Claude só consegue ler e mexer no seu arquivo do Figma por meio de um **conector** (também chamado de MCP). Há dois tipos que ajudam:

- **O conector oficial do Figma:** lê o arquivo, tira prints das telas e cria e edita elementos.
- **Um conector que lê a sua seleção:** com ele, você seleciona algo no Figma e diz "o que deixei selecionado". Isso economiza muita explicação.

Ligue os conectores nas configurações do Claude e faça um teste simples antes de começar: "liste as páginas do meu arquivo do Figma".

## As contas

Crie, ou separe, antes de começar:

1. Uma conta no **GitHub**.
2. Uma conta no **Figma**, com o arquivo do projeto criado.
3. Uma conta no **Chromatic**, entrando com o GitHub. Isso só será usado no capítulo 6.

## Como conversar com o Claude

Isso vale mais do que qualquer ferramenta.

**Peça uma coisa de cada vez, mas conte o objetivo maior.** "Quero um design system em HTML, CSS e JavaScript puro, que depois vai virar código. Agora, vamos começar pelas variables de cor." O Claude toma decisões melhores quando sabe aonde você quer chegar.

**Peça opinião antes de pedir execução.** Os melhores momentos do projeto começaram com "me ajude a entender qual a melhor forma" ou "faz sentido?". Ele explica as opções, recomenda uma, e você decide.

**Mostre em vez de descrever.** Selecione no Figma, mande um print ou cole o link. "O texto do card selecionado está sem contraste no tema claro" é mais rápido do que explicar onde fica o card.

**Revise e corrija sem medo.** O Claude erra. No nosso projeto, ele colocou o menu de pessoa logada numa tela de cadastro, deixou textos escuros sobre fundo escuro e sobrepôs documentações. Basta dizer o que está errado, e ele corrige.

**Peça para ele conferir o próprio trabalho.** "Revise todos os componentes e veja se algum usa valor solto em vez de variable" encontra problemas que você não veria.

**Respostas curtas funcionam.** Muitas vezes ele termina com uma pergunta ou uma lista de opções. "Opção A", "sim, pode seguir" ou "manter assim" bastam.

## Conversas longas e memória

Uma conversa muito longa é resumida automaticamente, e detalhes podem se perder. Por isso, o projeto guarda o que importa em arquivos, não só na conversa:

- as **regras do projeto** num arquivo que o Claude lê sempre (capítulo 1);
- o **roteiro** com as etapas e o que já foi feito (capítulo 5);
- as **decisões**, com o porquê de cada uma.

Se você precisar parar no meio, é com esses arquivos que você e o Claude voltam ao ponto certo.

## Pedido de exemplo

```
Quero criar um design system para o meu produto [descreva em uma linha].
Ele vai começar no Figma e depois virar código. Antes de fazer qualquer
coisa, me ajude a entender as etapas e o que preciso preparar.
```

---

[Próximo: Planejar o design system →](01-planejar.md)
