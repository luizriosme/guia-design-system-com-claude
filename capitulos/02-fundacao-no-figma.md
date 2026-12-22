# 2 · A fundação no Figma

**O que você vai ter no fim:** as variables do Figma organizadas (cores, espaçamentos, raios, tipografia e sombras), com tema escuro e claro, e uma biblioteca de ícones pronta para usar.

## Por que essa etapa existe

As **variables** do Figma são os **tokens** do design system: valores com nome, como `color/text/primary` ou `spacing/md`. Toda peça usa o nome, nunca o valor solto.

É isso que permite:

- trocar de tema claro para escuro com um clique;
- mudar uma cor no produto inteiro de uma vez;
- levar os mesmos valores para o código sem copiar à mão.

## Passo a passo

### 1. Crie as variables em camadas

A organização que funcionou tem duas camadas:

- **Primitivas:** a paleta bruta. Por exemplo, `purple/500 = #7C3AED` e `gray/900 = #111827`. Ninguém usa direto.
- **Semânticas:** o significado. Por exemplo, `color/bg/surface`, `color/text/primary` e `color/border/default`. Elas apontam para uma primitiva, e cada tema aponta para uma diferente.

Depois, crie as coleções de **espaçamento**, **raio**, **tipografia** (família, tamanho, peso, altura de linha) e **sombra**.

Você pode criar as variables à mão ou pedir ao Claude. Fizemos as duas coisas: criamos uma base, e o Claude revisou e apontou o que faltava.

### 2. Peça uma revisão do que falta

Antes de partir para os componentes, peça ao Claude para olhar as variables pensando nos componentes que você vai criar. No nosso caso, ele encontrou:

- estado de foco sem cor própria;
- tamanhos de ícone sem token;
- uma forma de canto especial sem token nenhum.

### 3. Ligue os estilos de texto às variables

Os **estilos de texto** do Figma (Título, Corpo, Legenda…) precisam usar as variables de fonte, não valores digitados. Esquecemos disso e só descobrimos numa revisão: os estilos tinham tamanhos fixos que não acompanhavam as variables. Peça essa ligação logo no começo.

### 4. Defina os temas

Na coleção de cores semânticas, crie um **modo** para cada tema, como Dark e Light. Cada variable semântica aponta para uma primitiva diferente em cada modo.

Para temas de datas comemorativas, a solução foi uma coleção à parte, só com as cores que mudam (a cor de destaque, por exemplo). Os outros valores continuam os mesmos. Fizemos um piloto com Natal, aprovamos, e depois criamos Halloween e Ano Novo.

### 5. Configure a biblioteca de ícones

Pedimos ao Claude para trazer a Lucide inteira para o Figma, como componentes, organizados pelas mesmas categorias do site da biblioteca. Foram mais de 2.000 ícones numa página própria.

A partir daí, todo ícone de qualquer componente ou tela vem dali.

Ícones exclusivos do produto, que a biblioteca não tinha, foram desenhados no mesmo estilo de traço e ficaram numa categoria separada.

### 6. Organize o arquivo

A estrutura de páginas que usamos:

| Página | Para quê |
|---|---|
| **Components** | Os componentes, agrupados em seções, cada um com sua documentação |
| **Icons** | A biblioteca de ícones |
| **Screens** | As telas finais, desktop e celular |
| **Assets** | Logos, imagens, ícones de app e artes de redes sociais |
| **Research** | Referências e telas antigas que serviram de ponto de partida |
| **Iterations** | Versões descartadas, guardadas para consulta |

## Pedidos de exemplo

```
Revise as variables do meu arquivo do Figma pensando nos componentes
que vamos criar (botão, campo, card, tabela, menu). Me diga o que
está faltando e o que está com nome confuso. Não mude nada ainda.
```

```
Quero usar a biblioteca de ícones Lucide no projeto, sempre. Traga os
ícones para uma página "Icons" como componentes, organizados pelas
categorias do site da Lucide.
```

```
Os estilos de texto não estão usando as variables de fonte. Ligue
todos às variables de família, tamanho, peso e altura de linha.
```

```
Além dos temas Dark e Light, quero temas de datas comemorativas.
Como preparar as variables para isso sem duplicar tudo? Faça um
piloto com Natal para eu avaliar.
```

## Cuidados

- **Nada de valor solto.** Se um componente tem uma cor digitada à mão, ele não muda com o tema. Peça revisões periódicas: "encontre valores que não usam variable".
- **Nomeie pelo significado, não pela aparência.** `color/text/danger` continua certo se o vermelho virar laranja; `color/red` não.
- **Teste o tema claro cedo.** Vários dos nossos problemas de contraste só apareceram no tema claro, depois de prontos.

---

[← Planejar](01-planejar.md) · [Próximo: Componentes no Figma →](03-componentes-no-figma.md)
