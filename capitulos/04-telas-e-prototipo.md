# 4 · Telas e protótipo

**O que você vai ter no fim:** todas as telas do produto no Figma, em desktop e celular, montadas só com os componentes, com os casos de erro mapeados e um protótipo navegável.

## Por que essa etapa existe

As telas testam o design system de verdade. É montando uma página inteira que você descobre:

- o componente que falta;
- a variante que ninguém previu;
- o espaçamento que não funciona no celular.

Melhor descobrir no Figma do que no código.

## Passo a passo

### 1. Mapeie as telas que existem

Se o produto já tem um site ou um protótipo antigo, coloque prints numa página de referência (a nossa se chamava **Research**). Peça ao Claude para:

1. listar cada tela;
2. sugerir uma ordem de construção;
3. dizer quais componentes cada tela vai usar e quais faltam.

### 2. Comece pela tela mais importante

A primeira tela (no nosso caso, a página inicial) é a que mais muda. Nela você vai:

- criar os componentes do produto (cabeçalho, rodapé, banner principal, cards específicos);
- testar variações de layout;
- decidir padrões que as outras telas herdam.

Vale explorar mais de uma versão. Fizemos uma página inicial nova, comparamos com a antiga e pedimos ao Claude uma avaliação pelos padrões atuais de experiência do usuário. Adotamos a nova e **removemos a antiga de vez**, revisando todas as telas para o novo padrão. Manter duas versões "por segurança" só gera confusão.

### 3. Separe o que é do design system do que é do produto

Nem todo componente é do design system:

- **Do design system:** genéricos, servem para qualquer produto. Botão, campo, tabela, diálogo.
- **Do produto:** carregam textos, dados e regras do seu negócio. Cabeçalho com o seu menu, card de planos, banner de eventos.

Organizamos os do produto numa seção própria ("Site"). No código, essa separação vira duas pastas (capítulo 5). Ela é o que mantém o design system reaproveitável.

### 4. Pense em cada estado da tela

Para cada tela, mapeie:

- **pessoa logada e não logada:** o cabeçalho e o conteúdo mudam;
- **casos de erro:** campo vazio, senha errada, código expirado, sem conexão;
- **estado vazio:** a lista sem itens;
- **carregando.**

Pedimos ao Claude, por exemplo: "na tela de entrar, mapeie todos os casos de erro, como clicar em entrar sem preencher login ou senha".

### 5. Faça desktop e celular

Para cada tela, faça as duas versões. Aplique uma grade (layout guide) nas duas e peça ao Claude para ajustar componentes e telas para respeitar as margens e colunas.

Componentes que mudam muito entre os tamanhos (como o cabeçalho, que vira menu sanfonado no celular) merecem variantes próprias, incluindo o menu aberto.

### 6. Não esqueça as páginas "chatas"

São as que todo produto precisa e ninguém desenha:

- erros (404, 500, sem permissão, acesso bloqueado);
- manutenção;
- navegador não suportado;
- termos de uso e privacidade.

Fizemos uma seção só para "Erros e status", e todas usam os mesmos componentes.

### 7. Monte o protótipo navegável

Com as telas prontas, pedimos ao Claude para criar um protótipo numa página separada, ligando as telas e os estados de hover, **sem mexer nas telas originais**. Serve para testar o fluxo com outras pessoas antes do código.

### 8. Prepare os assets

Na página **Assets** ficam:

- logos e imagens de fundo;
- ícones do app para iOS, Android e favicon da web;
- fotos de perfil e capas para cada rede social;
- a **imagem de compartilhamento** (OG Image), que aparece quando alguém cola o link do site numa conversa ou rede social.

O Claude gera variações de tamanho a partir de uma imagem base.

## Pedidos de exemplo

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

## Cuidados

- **Confira o contexto de cada tela.** O Claude colocou o cabeçalho de pessoa logada na tela de cadastro, onde a pessoa ainda não tem conta. Esse tipo de erro é fácil de ver e fácil de corrigir.
- **Peça para listar antes de construir muitas telas.** "Mapeie e monte um plano" antes de "construa tudo" evita retrabalho.
- **Deixe as explorações descartadas numa página separada,** não misturadas com as telas finais.

---

[← Componentes no Figma](03-componentes-no-figma.md) · [Próximo: Do Figma ao código →](05-do-figma-ao-codigo.md)
