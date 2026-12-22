# 3 · Componentes no Figma

**O que você vai ter no fim:** os componentes do design system no Figma, com variantes, estados e uma documentação curta ao lado de cada um.

## Por que essa etapa existe

O componente no Figma é o "contrato" do que vai virar código. Se as variantes, os estados e os nomes estiverem certos aqui, passar para o código vira tradução, não invenção.

## Passo a passo

### 1. Parta da Base UI

Antes de desenhar o primeiro componente, abra a [documentação da Base UI](https://base-ui.com) (a fundação escolhida no [capítulo 1](01-planejar.md)). Para cada componente, ela responde as perguntas que mais geram retrabalho:

| Pergunta | Onde a Base UI responde | O que vira no seu Figma |
|---|---|---|
| Que componentes eu preciso? | A lista de componentes | O seu inventário, mais os específicos do produto |
| De que partes ele é feito? | A seção de anatomia | As camadas do componente, com os mesmos nomes em inglês |
| Que estados ele tem? | Os atributos de estado (aberto, selecionado, desabilitado, inválido…) | As variantes de `State` |
| Como funciona pelo teclado? | A seção de acessibilidade e teclado | A parte "Comportamento" da documentação |
| O que o leitor de tela anuncia? | A seção de acessibilidade | A parte "Acessibilidade" da documentação |

Na prática, pedíamos ao Claude: "leia a página do componente na Base UI e monte o nosso com a mesma anatomia e os mesmos estados, usando as nossas variables". O resultado já nascia com a estrutura certa e com nomes que o código ia usar.

A Base UI não decide a aparência. Cores, formas, tamanhos e espaçamentos vêm das suas variables. Também não limita o inventário: componentes que ela não tem (no nosso caso, o campo de código de verificação de 6 dígitos) foram criados seguindo o mesmo jeito de pensar anatomia, estados e teclado.

### 2. Peça uma ordem de construção

Comece pela lista da Base UI e acrescente o que é só do seu produto. Componentes dependem uns dos outros. O campo de texto usa ícone, e o card de login usa campo e botão. Peça ao Claude uma ordem que comece pelos mais simples. A nossa ficou mais ou menos assim:

1. **Básicos:** botão, ícone, badge, avatar, separador.
2. **Formulário:** campo de texto, senha, seleção, checkbox, radio, switch, código de verificação.
3. **Feedback:** alerta, aviso flutuante (toast), indicador de carregamento, estado vazio.
4. **Navegação:** abas, paginação, breadcrumb, menu.
5. **Estrutura:** card, tabela, diálogo, tooltip.

Ele propõe um grupo, você aprova, ele constrói, você revisa. Depois vem o próximo grupo.

### 3. Use variantes em vez de cópias

Uma **variante** é uma versão do mesmo componente que muda uma propriedade. Exemplos:

- `Variant`: Primary, Secondary, Ghost, Destructive;
- `Size`: sm, md, lg;
- `State`: Default, Hover, Focus, Disabled.

Um caso que ilustra bem: queríamos botões com canto arredondado e botões com canto chanfrado (cortado na diagonal). A primeira ideia era fazer um componente novo. A pergunta certa foi: "dá para escolher o formato como escolho Primary ou Secondary?". Deu: virou a propriedade `Shape`, com os valores `Radius` e `Chamfer`. Um componente, duas formas, e todos os outros componentes passaram a aceitar a mesma propriedade.

### 4. Ligue tudo às variables

Cada cor, espaçamento, raio e sombra do componente precisa usar uma variable. Peça isso explicitamente, e confira depois.

Fizemos uma revisão de espaçamentos no meio do caminho e encontramos dezenas de gaps e paddings com números soltos.

### 5. Inclua todos os estados

Para cada componente interativo, peça os estados:

- padrão;
- passar o mouse (hover);
- foco pelo teclado;
- pressionado;
- desabilitado;
- carregando, quando fizer sentido;
- erro, nos campos.

O estado de **foco** é o mais esquecido e o mais importante para quem navega pelo teclado.

### 6. Documente cada componente

Ao lado de cada componente, criamos um card chamado **"Doc — Nome do componente"**, com:

- **Para que serve** e quando usar (e quando não usar);
- **Referência:** o link para a página do componente na Base UI, quando houver;
- **Anatomia:** as partes do componente;
- **Propriedades e variantes**, com os nomes que vão para o código;
- **Comportamento:** o que acontece no clique, no teclado, no erro;
- **Acessibilidade:** contraste, foco, leitura por leitor de tela;
- **Código:** um exemplo de como vai ser usado.

Essa documentação serve para três públicos: o time de design, o time de desenvolvimento e o Claude, que lê os cards antes de escrever o código.

Uma regra que ajudou: **todo componente novo ganha o card de documentação, sem precisar pedir.** Guarde isso nas regras do projeto.

### 7. Organize em seções

Agrupe os componentes em **seções** do Figma, numeradas (01 · Básicos, 02 · Formulário…). Com dezenas de componentes, achar as coisas vira um problema rápido.

### 8. Faça uma auditoria antes de seguir

Quando os componentes estiverem prontos, peça uma revisão geral:

- tudo usa variables?
- a anatomia e os estados batem com a referência da Base UI?
- todos os componentes têm documentação?
- os nomes seguem o padrão em inglês?
- há componentes soltos, duplicados ou sem uso?
- o contraste passa nos dois temas?

## Pedidos de exemplo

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

## Cuidados

- **Revise cada lote antes de seguir.** Erros pequenos se repetem nos componentes seguintes se não forem corrigidos cedo. Tivemos um badge com texto escuro demais e um avatar sem opção de imagem, e ambos apareceram na revisão do lote.
- **Cuidado com documentação sobreposta.** Ao criar muitos cards, o Claude às vezes coloca um em cima do outro. Peça para ele conferir o posicionamento.
- **Limpe as sobras.** Exemplos de teste e instâncias soltas se acumulam. Peça para apagar quando aprovar.

---

[← A fundação no Figma](02-fundacao-no-figma.md) · [Próximo: Telas e protótipo →](04-telas-e-prototipo.md)
