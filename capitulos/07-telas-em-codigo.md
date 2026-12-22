# 7 · As telas em código

**O que você vai ter no fim:** as páginas do site em código, iguais ao Figma, em desktop e celular, montadas só com os componentes do design system e prontas para o time de back-end ligar aos dados reais.

## Por que essa etapa existe

É a prova final do design system. Se uma página inteira sai só com os componentes e os tokens, sem CSS solto e sem gambiarra, o design system está completo. Quando falta algo, ele aparece aqui.

## Passo a passo

### 1. Monte a base do site primeiro

Antes da primeira página, peça a estrutura comum a todas:

- **o servidor local:** um comando que abre o site no seu navegador e recarrega quando um arquivo muda;
- **o esqueleto das páginas:** cabeçalho, rodapé, área de conteúdo, tema;
- **as peças do produto:** os componentes da seção "Site" do Figma (cabeçalho, rodapé, banner, cards), cada um com código, story e README;
- **dados de exemplo:** arquivos JSON com conteúdo realista (notícias, ranking, produtos). As páginas leem dali até o back-end existir.

### 2. Construa por seções, um PR por seção

Agrupe as páginas como no Figma e faça uma seção por PR:

1. páginas públicas;
2. entrar, cadastro, recuperação de senha;
3. listas e rankings;
4. loja;
5. área logada (em partes);
6. erros e status.

Assim cada revisão fica de um tamanho que dá para conferir com calma.

### 3. Compare com o Figma, tela a tela

Para cada página, o Claude lê a tela no Figma antes de construir e compara o resultado depois. Você confere no navegador:

- desktop e celular;
- tema claro e escuro;
- os links e botões levam aonde deveriam?
- os casos de erro aparecem?

Exemplos do que encontramos assim: os links do menu que não levavam às páginas, as cores das categorias de notícia diferentes entre a página inicial e a lista e um banner com o conteúdo desalinhado em relação ao Figma.

### 4. Deixe os "ganchos" para o back-end

O time de back-end vai trocar os dados de exemplo por dados reais. Para facilitar, peça ao Claude para:

- concentrar os dados em arquivos JSON separados das páginas;
- disparar um **evento** em cada ação importante (enviar formulário, comprar, sair), que o back-end pode interceptar;
- documentar no README do site onde cada dado entra.

Assim o back-end não precisa mexer no visual para integrar.

### 5. Inclua o que a web moderna pede

Peça, em todas as páginas:

- **título e descrição** para buscadores;
- **imagem de compartilhamento** (OG Image) e as tags para redes sociais;
- **ícones** do site (favicon e ícones para celular);
- **dados estruturados** para buscadores (JSON-LD);
- um arquivo **`llms.txt`**, que explica o site para IAs.

Deixamos isso anotado desde a fase do Figma, para não esquecer.

### 6. Faça uma auditoria no fim

Com todas as páginas prontas, peça:

- uma varredura em todas as rotas (todas abrem sem erro?);
- a busca de CSS solto ou valores fora dos tokens;
- a busca de elementos que não existem no design system;
- a conferência de imagens quebradas.

Na nossa auditoria, várias páginas de erro tinham estilos próprios. Elas foram refeitas só com componentes.

## Pedidos de exemplo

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

## Cuidados

- **O back-end pode ser de outro time.** Nosso papel foi deixar as páginas prontas e os ganchos claros. A integração é outra etapa.
- **Peças do produto não sobem para o design system sem pensar.** Se uma peça carrega textos e regras do seu negócio, ela fica no site. Só vira componente do design system se servir para outros produtos.
- **Revise no celular de verdade,** não só redimensionando a janela, pelo menos nas telas principais.

---

[← Catálogo com Storybook e Chromatic](06-storybook-e-chromatic.md) · [Próximo: Artes para redes sociais →](08-redes-sociais.md)
