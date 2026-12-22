# 6 · Catálogo com Storybook e Chromatic

**O que você vai ter no fim:** um catálogo online com todos os componentes, onde qualquer pessoa do time vê e testa cada um. Também uma revisão visual automática que mostra o que mudou a cada PR.

## Conceitos rápidos

- **Storybook:** um site com todos os componentes do design system. Cada exemplo (uma "story") mostra o componente numa situação: botão primário, botão desabilitado, campo com erro. Dá para mudar as propriedades na tela e ver o resultado.
- **Chromatic:** um serviço que publica o Storybook num link e tira prints de cada story. Em cada PR, ele compara os prints com os da `main` e mostra o que mudou visualmente. Você aprova ou recusa.
- **Secret:** um valor sigiloso (como uma senha de acesso) guardado no GitHub, que os processos automáticos usam sem que ninguém o veja.
- **Workflow:** um processo automático do GitHub que roda sozinho em cada PR ou mudança.

## Por que essa etapa existe

Sem catálogo, ninguém sabe o que já existe, e cada pessoa recria o botão do seu jeito. Sem revisão visual, uma mudança pequena no CSS quebra dez componentes, e ninguém percebe até chegar no ar.

## Passo a passo

### 1. Configure o Storybook

Peça ao Claude para configurar o Storybook no pacote do design system, com:

- uma story para cada variante e estado importante;
- a troca de tema (Dark e Light) na barra do catálogo;
- a documentação (o README) aparecendo junto de cada componente;
- seções organizadas como no Figma.

Rode no seu computador e navegue por tudo antes de publicar.

### 2. Crie o projeto no Chromatic

Esta parte é com você, porque envolve a sua conta:

1. Entre no Chromatic com a conta do GitHub.
2. Crie um projeto ligado ao repositório.
3. O Chromatic mostra um **token do projeto**. Copie.
4. No GitHub, vá em **Settings → Secrets and variables → Actions → New repository secret**. Crie um secret com o nome que o Claude indicar (por exemplo `CHROMATIC_PROJECT_TOKEN`) e cole o token.

> **Importante:** nunca cole esse token numa conversa, num arquivo ou num print. Se ele aparecer por engano, gere um novo no Chromatic e atualize o secret. O Claude não precisa ver o token: o workflow lê o secret direto do GitHub.

### 3. Crie o workflow

Peça ao Claude o workflow que publica o Storybook no Chromatic. O nosso:

- roda em cada PR e em cada mudança na `main`;
- **só roda quando algo visual muda**, o que poupa capturas do plano gratuito;
- recaptura só as stories afetadas (o recurso se chama TurboSnap);
- captura cada story no tema escuro, no claro e em tamanho de celular;
- em PR, mudança visual fica esperando aprovação; na `main`, vira a nova referência.

### 4. Aprenda o ciclo de revisão

Em cada PR com mudança visual:

1. O Chromatic mostra o check **UI Tests** como pendente.
2. Abra o link e veja os prints lado a lado (antes e depois).
3. Se a mudança é a esperada, **aceite**. Se não, recuse, e o Claude corrige.
4. Com tudo aceito, o PR pode ser mesclado.

### 5. Compartilhe o link

O link do Storybook na `main` é o endereço do catálogo para o time. No plano gratuito, ele é privado, e só quem tem acesso ao repositório no GitHub consegue ver.

## Pedidos de exemplo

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

## Cuidados

- **Mande prints quando travar.** Na configuração do Chromatic, mandamos várias telas ("agora está assim"), e o Claude orientou cada passo.
- **Cuidado com o que aparece nos prints.** Antes de mandar, confira se não há token, senha ou dado pessoal na imagem.
- **Fique de olho no limite do plano gratuito.** Por isso o workflow só roda quando algo visual muda.
- **Na `main`, as mudanças viram referência automaticamente.** Revise bem no PR: é ali que você aprova.

---

[← Do Figma ao código](05-do-figma-ao-codigo.md) · [Próximo: As telas em código →](07-telas-em-codigo.md)
