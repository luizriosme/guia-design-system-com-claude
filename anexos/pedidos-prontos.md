# Pedidos prontos

Todos os pedidos de exemplo do guia, por capítulo. Copie, troque o que está entre colchetes e adapte ao seu projeto.

## [0 · Antes de começar](../capitulos/00-antes-de-comecar.md)

```
Quero criar um design system para o meu produto [descreva em uma linha].
Ele vai começar no Figma e depois virar código. Antes de fazer qualquer
coisa, me ajude a entender as etapas e o que preciso preparar.
```

## [1 · Planejar o design system](../capitulos/01-planejar.md)

```
Vou criar um design system que começa no Figma e depois vira código.
Me ajude a decidir: com que tecnologia fazer os componentes, em que
idioma ficam os nomes técnicos, como os nomes do Figma viram código e
que biblioteca de componentes usar como referência de estrutura e
comportamento.
Explique as opções em linguagem simples e recomende uma.
```

```
Com base no que decidimos, escreva as regras do projeto num formato
que você consiga seguir sempre. Guarde na sua memória e, quando
criarmos o repositório, coloque no CLAUDE.md.
```

## [2 · A fundação no Figma](../capitulos/02-fundacao-no-figma.md)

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

## [3 · Componentes no Figma](../capitulos/03-componentes-no-figma.md)

```
Vamos criar os componentes do design system usando a Base UI
(base-ui.com) como fundação de anatomia, estados, teclado e
acessibilidade. O visual vem das nossas variables. Proponha uma ordem
de construção, começando pelos mais simples, e agrupe em lotes. Para
cada componente: variantes, tamanhos, todos os estados (incluindo
foco), tudo ligado às variables e um card "Doc — Nome" ao lado, com
o link da referência na Base UI.
```

```
Existe uma forma de manter os dois estilos de canto e escolher qual
usar no botão, como uma variante? Se sim, aplique a mesma propriedade
nos outros componentes que fazem sentido.
```

```
O componente que deixei selecionado está com pouco contraste no tema
claro. Corrija usando as variables certas e confira os outros
componentes com o mesmo problema.
```

```
Faça uma auditoria em todos os componentes: variables, documentação,
nomes em inglês, estados de foco e contraste nos dois temas. Me
mostre a lista antes de corrigir.
```

## [4 · Telas e protótipo](../capitulos/04-telas-e-prototipo.md)

```
Na página Research há prints do site atual. Mapeie cada tela, sugira
uma ordem para reconstruirmos com o design system e diga que
componentes faltam para cada uma.
```

```
Compare a página inicial atual com a versão de teste e avalie qual
segue melhor os padrões modernos de experiência do usuário. Recomende
uma, e depois atualize as outras telas para o padrão escolhido.
```

```
Na tela de entrar, mapeie todos os casos de erro e crie uma tela para
cada um no Figma: campos vazios, senha errada, conta bloqueada,
código expirado.
```

```
Crie um protótipo navegável na página Prototype ligando as telas, com
os estados de hover dos botões. Não altere nada na página Screens.
```

## [5 · Do Figma ao código](../capitulos/05-do-figma-ao-codigo.md)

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

## [6 · Catálogo com Storybook e Chromatic](../capitulos/06-storybook-e-chromatic.md)

```
Configure o Storybook no design system, com uma story para cada
variante e estado, troca de tema Dark/Light e o README de cada
componente na documentação. Organize as seções como no Figma.
```

```
Vou publicar o Storybook no Chromatic. Me guie passo a passo no que
preciso fazer na minha conta e no GitHub, e crie o workflow. O token
vai ficar num secret: não me peça para colar aqui.
```

```
O Chromatic está mostrando esta tela [print]. O que preciso fazer?
```

## [7 · As telas em código](../capitulos/07-telas-em-codigo.md)

```
Vamos começar as telas. Primeiro monte a base do site: servidor local,
esqueleto das páginas, as peças da seção "Site" do Figma (com story e
README) e dados de exemplo em JSON. Abra um PR.
```

```
Siga com a seção [nome] do roteiro. Para cada página: leia a tela no
Figma, monte só com componentes e tokens, confira desktop, celular e
os dois temas. Me avise o que não ficou igual ao Figma.
```

```
Estou tentando acessar as páginas pelo menu do cabeçalho e não
direciona. Verifique todos os links do site.
```

```
Faça uma auditoria em todas as páginas: rotas que não abrem, CSS fora
dos tokens, elementos inexistentes e imagens quebradas.
```

## [8 · Artes para redes sociais](../capitulos/08-redes-sociais.md)

```
Crie um padrão de post para todas as redes sociais que usamos, em
todos os tamanhos recomendados por cada uma, usando o design system.
Faça como componente com propriedades para trocar título, texto,
imagem e botão.
```

```
Com base na imagem selecionada, crie as fotos de perfil e as capas
para cada rede social, e a imagem de compartilhamento do site.
```

```
Leve as artes de redes sociais para o código, com um comando que
exporta o PNG no tamanho certo. Coloque tudo no Storybook numa seção
"Redes sociais".
```

## [9 · Uma skill para o Claude](../capitulos/09-skill-do-claude.md)

```
Quero uma skill do Claude Code dentro do repositório para que outras
pessoas construam telas, fluxos e posts no padrão do design system.
Ela deve procurar o que já existe antes de construir, usar só tokens e
componentes, e conferir o resultado no fim. Crie também testes com e
sem a skill para compararmos.
```

```
Escreva um guia em português ensinando o time a usar a skill: como
pedir, o que acontece e como revisar.
```

## [10 · Publicar e compartilhar](../capitulos/10-publicar-e-compartilhar.md)

```
Faça uma revisão geral do projeto como se você fosse a primeira pessoa
do time chegando. Estamos prontos para compartilhar? Teste a instalação
do zero, todas as páginas, o catálogo e procure dados sensíveis no
histórico. Me dê um veredito e a lista de pendências.
```

```
Revise toda a documentação e o README. Garanta que exista uma seção de
primeiro dia no time e um guia de uso da skill.
```

```
Crie um workflow que roda em todo PR e confere as regras do design
system, os tokens e os catálogos da skill. Atualize a versão para
1.0.0 e, depois do merge, crie a tag e a release.
```

```
Que orientação posso mandar para a pessoa que convidei? Algo curto.
```
