# 9 · Uma skill para o Claude

**O que você vai ter no fim:** uma skill dentro do repositório que ensina o Claude a construir no padrão do seu design system. Qualquer pessoa do time pede uma tela, um fluxo ou um post em português e recebe algo consistente com o resto, sem conhecer o projeto a fundo.

## Conceitos rápidos

- **Skill:** um pacote de instruções e materiais de consulta que o Claude carrega quando o pedido tem a ver com aquele assunto. É como um manual que ele lê antes de trabalhar.
- **Eval (teste da skill):** um pedido de exemplo com critérios de "o que é um bom resultado". Serve para conferir se a skill realmente ajuda.

## Por que essa etapa existe

O `CLAUDE.md` diz as regras. A skill vai além:

- **o processo:** o que procurar antes de construir, como montar, como conferir;
- **o catálogo:** que componentes, peças, tokens e ícones existem;
- **as receitas:** como fazer cada tipo de entrega (página pública, formulário, tabela, post).

Sem a skill, o Claude acerta boa parte, mas pode inventar um visual novo ou deixar de usar um componente que já existe. Com ela, ele procura primeiro e confere no fim.

## Passo a passo

### 1. Decida onde a skill mora

Colocamos a skill **dentro do repositório** (`.claude/skills/ds/`). Qualquer sessão do Claude Code aberta na pasta já carrega a skill, e ela acessa o código de verdade: lê os READMEs e copia as páginas parecidas, em vez de depender de uma cópia que envelhece.

### 2. Peça a estrutura

A nossa skill tem:

```
.claude/skills/ds/
  SKILL.md             o processo: entender o pedido → achar o que existe → construir → conferir
  references/
    recipes.md         receitas escritas à mão: página, formulário, tabela, post…
    components.md      catálogo gerado dos componentes
    site.md            catálogo gerado das peças e páginas do site
    tokens.md          catálogo gerado dos tokens
    icons.md           catálogo gerado dos ícones
  scripts/
    build-catalog.mjs  gera os catálogos a partir do repositório
    check.mjs          confere se um arquivo segue as regras
  evals/               pedidos de teste e critérios
```

### 3. Gere os catálogos automaticamente

Os catálogos são gerados a partir do próprio repositório com um comando (`npm run skill`). A fonte da verdade continua nos READMEs e nos tokens, e a skill nunca fica desatualizada por esquecimento.

### 4. Crie a conferência automática

Um script (`npm run skill:check`) aponta o que fere as regras:

- cor ou medida solta em vez de token;
- elemento que não existe no design system;
- ícone que não existe na biblioteca;
- framework no código.

Ele serve para a skill conferir o próprio trabalho, e para qualquer pessoa antes de abrir um PR.

### 5. Teste com e sem a skill

Escrevemos três pedidos de teste: uma página pública, uma tela da área logada e um post. Rodamos cada um **com** e **sem** a skill e comparamos.

- Com a skill, os três passaram em todos os critérios.
- Sem a skill, o resultado foi parecido numa das páginas, mas sem a conferência no fim.

O teste mostrou onde a skill agregava (foco e verificação), e o que ajustar nas receitas.

### 6. Escreva um guia de uso

A skill é para outras pessoas usarem. Escreva um guia curto em português (`docs/skill.md`), com:

- o que ela faz;
- como pedir, com exemplos;
- o que acontece depois do pedido;
- como revisar o resultado.

## Como alguém do time usa

1. Clona o repositório e abre o Claude Code na pasta.
2. Pede do jeito que falaria com uma pessoa do time:

```
cria a página de perguntas frequentes, no mesmo estilo das outras páginas públicas
```

3. O Claude:
   - procura páginas e componentes parecidos;
   - monta a página;
   - roda a conferência;
   - mostra o resultado e o que não conseguiu verificar.

Para chamar a skill direto, comece com a barra e o nome dela: `/ds cria a página…`.

## Pedidos de exemplo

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

## Cuidados

- **A skill não substitui a revisão humana.** Ela aumenta a chance de acertar, mas alguém ainda precisa olhar o resultado no navegador e comparar com o Figma.
- **Mantenha os catálogos em dia.** Coloque `npm run skill` na lista do que fazer ao criar um componente novo. No capítulo 10, isso vira uma conferência automática.
- **Teste com pedidos reais,** do jeito que o time pediria, não com pedidos perfeitos.

---

[← Artes para redes sociais](08-redes-sociais.md) · [Próximo: Publicar e compartilhar →](10-publicar-e-compartilhar.md)
