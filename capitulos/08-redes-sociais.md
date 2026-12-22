# 8 · Artes para redes sociais

**O que você vai ter no fim:** modelos de post, fotos de perfil, capas e imagem de compartilhamento feitos com o design system, exportados em PNG no tamanho certo de cada rede com um comando.

## Por que essa etapa existe

A marca não vive só no site. Posts e capas feitos à mão, cada um de um jeito, quebram a consistência que o design system construiu. Com as artes feitas a partir dos mesmos tokens e componentes:

- quem monta um post só escolhe o formato e troca o texto e a imagem;
- o resultado segue o padrão automaticamente;
- num tema de data comemorativa, as artes mudam de cor junto com o site.

## Passo a passo

### 1. Desenhe os modelos no Figma

Na página **Assets**, peça ao Claude um padrão de post para cada rede e cada tamanho recomendado:

- feed quadrado e vertical;
- stories;
- vídeo curto;
- capa de vídeo;
- banner de comunidade.

Peça também as fotos de perfil e as capas de cada rede, e a imagem de compartilhamento do site.

Nós transformamos o post num componente com propriedades (formato, título, texto, imagem e botão), para trocar o conteúdo sem desmontar o layout.

### 2. Leve para o código

Cada modelo vira uma peça em código, numa pasta própria (`apps/social`), usando os mesmos tokens e componentes do site. Os tamanhos de cada rede ficam num único arquivo de configuração, lido pelas peças, pela galeria e pelo exportador.

### 3. Exporte em PNG com um comando

Um script abre a peça no Chrome sem janela e salva o PNG no tamanho final. Exemplo:

```bash
npm run social -- post --format stories --title "Manutenção programada" --text "Voltamos às 14h"
```

O arquivo sai pronto para publicar.

### 4. Coloque no catálogo

As artes aparecem no Storybook numa seção **Redes sociais**, para todo mundo ver os formatos disponíveis.

## Pedidos de exemplo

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

## Cuidados

- **As artes são imagens e não mudam com o tema de quem vê.** Escolha um tema (o nosso foi o escuro) e fixe. Tivemos um post que, puxado no tema claro, ficou com textos escuros sobre a imagem, sem leitura.
- **Os tamanhos de cada rede não são tokens.** São exigências de cada plataforma. Guarde num arquivo de configuração e revise de tempos em tempos, porque as redes mudam.
- **Evite palavra sozinha na última linha** dos títulos. Ajuste o texto ou a quebra.

---

[← As telas em código](07-telas-em-codigo.md) · [Próximo: Uma skill para o Claude →](09-skill-do-claude.md)
