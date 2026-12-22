# 1 · Planejar o design system

**O que você vai ter no fim:** as decisões de base tomadas e escritas, e um arquivo de regras que o Claude vai seguir em todo o projeto.

## Por que essa etapa existe

Algumas escolhas são baratas no começo e caras depois. Trocar o nome de uma propriedade de português para inglês quando já existem 40 componentes e 70 telas significa revisar tudo. Decidir antes leva uma conversa.

## As decisões que valem tomar agora

Você não precisa saber as respostas sozinho. Peça ao Claude para explicar cada opção e recomendar uma. Estas foram as que tomamos, com o porquê.

### 1. Com que tecnologia o código vai ser feito

Escolhemos **HTML, CSS e JavaScript puros**, sem framework (como React ou Vue). Os motivos:

- o site fica leve;
- não depende de uma biblioteca que pode envelhecer;
- qualquer pessoa desenvolvedora consegue manter.

Os componentes viraram **Web Components**: elementos HTML próprios, como `<ds-button>`, que funcionam em qualquer página, com ou sem framework.

Se o seu time já usa um framework, tudo bem. O processo do guia é o mesmo. O que importa é decidir antes e escrever a decisão.

### 2. Em que idioma ficam os nomes

Decidimos assim:

- **Nomes técnicos em inglês:** componentes, propriedades, variantes, arquivos e camadas do Figma. Por exemplo, `variant="primary"` e `size="lg"`.
- **Documentação e textos de tela em português.**

Misturar idiomas nos nomes técnicos confunde. Fizemos essa troca no meio do projeto, e ela custou uma revisão inteira.

### 3. Como os nomes do Figma viram código

Estabeleça que o nome no Figma e no código é o mesmo. `Variant=Primary` no Figma vira `variant="primary"` no código. Assim ninguém precisa de tabela de tradução.

### 4. Quem decide em caso de dúvida

Nossa regra foi esta: **o Figma decide o visual, e os tokens decidem os valores.** Se o código e o Figma discordam sobre a aparência de um botão, vale o Figma. Se discordam sobre o valor de um espaçamento, vale o token.

### 5. Que temas o produto vai ter

Pense agora em:

- tema escuro e claro;
- temas de datas comemorativas (Natal, Halloween);
- marcas diferentes.

Preparamos temas sazonais desde cedo. Foi fácil porque as cores já eram todas variables. Se tivessem sido digitadas soltas nas telas, seria um retrabalho enorme.

### 6. Qual biblioteca de ícones usar

Escolha **uma só**, de preferência aberta e grande, e use sempre. Usamos a [Lucide](https://lucide.dev). Ícones exclusivos do produto (os símbolos que só ele tem) ficam numa família à parte, com o mesmo estilo de traço.

### 7. Acessibilidade mínima

Defina o mínimo agora:

- contraste mínimo **WCAG 2.1 AA** nos dois temas;
- todo controle funcionando pelo teclado, com foco visível;
- botões só com ícone com nome acessível.

Quando é regra desde o início, o Claude confere em cada componente.

### 8. O que fica fora

Tão importante quanto o que entra. No nosso projeto, um aplicativo de computador e uma versão instalável do site (PWA) foram retirados no caminho. Cortar cedo evita gastar tempo com o que não vai sair.

## O arquivo de regras

Todas essas decisões vão num arquivo chamado **`CLAUDE.md`**, na pasta principal do projeto. O Claude Code lê esse arquivo sozinho toda vez que trabalha ali. É a forma de ele "lembrar" das regras em qualquer conversa, mesmo meses depois.

Um modelo para começar:

```markdown
# Design system — regras do projeto

## Base técnica
- HTML, CSS e JavaScript puros. Nada de framework no código que vai para o navegador.
- Componentes são Web Components com o prefixo `ds-` (ex.: `<ds-button>`).

## Tokens
- Cor, espaçamento, raio, tipografia e sombra vêm só dos tokens.
- No CSS, use sempre `var(--ds-…)`. Nunca escreva cor ou medida solta.
- O tema padrão é Dark; o Light também precisa funcionar.

## Nomes e idioma
- API em inglês: componentes, propriedades, variantes, eventos, arquivos.
- Documentação e textos de interface em português.
- `Variant=Primary` no Figma vira `variant="primary"` no código.

## Ícones
- Só Lucide e os ícones exclusivos do projeto.

## Acessibilidade
- HTML semântico primeiro.
- Todo controle funciona pelo teclado e tem foco visível.
- Contraste mínimo WCAG 2.1 AA nos dois temas.

## Fonte de design
- Em dúvida entre o código e o Figma, o Figma decide o visual; os tokens decidem os valores.

## Organização
- Todo componente novo ganha código, exemplo no catálogo e documentação em português.
```

No começo, enquanto tudo ainda está só no Figma, você pode guardar essas regras na memória do Claude ("lembre que…"). Quando o repositório existir (capítulo 5), elas passam para o `CLAUDE.md`.

## Pedidos de exemplo

```
Vou criar um design system que começa no Figma e depois vira código.
Me ajude a decidir: com que tecnologia fazer os componentes, em que
idioma ficam os nomes técnicos e como os nomes do Figma viram código.
Explique as opções em linguagem simples e recomende uma.
```

```
Com base no que decidimos, escreva as regras do projeto num formato
que você consiga seguir sempre. Guarde na sua memória e, quando
criarmos o repositório, coloque no CLAUDE.md.
```

## Cuidados

- **Não pule esta etapa por pressa.** A troca de idioma no meio do projeto foi a decisão mais cara que adiamos.
- **Escreva o porquê, não só o quê.** Daqui a três meses, alguém vai perguntar "por que não usamos React?". A resposta precisa estar escrita.

---

[← Antes de começar](00-antes-de-comecar.md) · [Próximo: A fundação no Figma →](02-fundacao-no-figma.md)
