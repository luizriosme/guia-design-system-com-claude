# 10 · Publicar e compartilhar

**O que você vai ter no fim:** a versão 1.0 marcada, a documentação revisada, uma conferência automática em cada PR e o time com acesso e um caminho claro para o primeiro dia.

## Por que essa etapa existe

Um design system que só uma pessoa sabe usar não é um design system. Esta etapa transforma o projeto pessoal em algo que o time adota.

## Passo a passo

### 1. Peça uma revisão de "pronto para compartilhar"

Antes de convidar alguém, peça ao Claude uma auditoria completa, como se ele fosse a primeira pessoa do time chegando. A nossa conferiu:

- **instalação do zero:** clonar o repositório numa pasta nova e rodar a instalação funciona?
- **comandos:** os scripts geram tudo sem diferença em relação ao que está salvo?
- **páginas:** todas as rotas abrem sem erro, sem elementos quebrados?
- **catálogo:** o Storybook compila?
- **segurança:** há senha, token ou dado sensível no histórico do repositório?
- **documentação:** o README explica o que é, como instalar e por onde começar?

O resultado veio com um veredito ("pronto, com estas pendências") e uma lista do que faltava.

### 2. Revise toda a documentação

Peça uma revisão de todos os documentos:

- **README:** o que é, como instalar, os comandos e os links para o resto;
- **CONTRIBUTING:** como trabalhar no projeto, incluindo uma seção **"Primeiro dia no time"**;
- **roteiro:** as etapas concluídas e as pendências reais;
- **decisões:** o porquê de cada escolha;
- **CHANGELOG:** o histórico do que mudou em cada versão;
- **guia da skill.**

Aproveite para tirar o que saiu do escopo. Removemos uma etapa inteira (aplicativo instalável) que não ia mais acontecer.

### 3. Ative a conferência automática

Crie um workflow que roda em todo PR e confere:

- as regras do design system (o `skill:check` do capítulo 9);
- se o CSS de tokens está em dia com os JSON;
- se os catálogos da skill estão em dia com o código.

Se algo falha, o PR mostra o erro e o que fazer. Assim as regras valem para todo mundo, não só para quem lembra delas.

### 4. Marque a versão 1.0

Peça ao Claude para:

1. atualizar a versão nos arquivos do projeto para `1.0.0`;
2. fechar o CHANGELOG da versão;
3. depois do merge, criar a **tag** `v1.0.0` e uma **release** no GitHub com o resumo.

A versão dá ao time um ponto de referência: "isso funciona a partir da 1.0".

### 5. Convide o time

- **GitHub:** em **Settings → Collaborators**, convide cada pessoa:
  - escrita, para quem vai abrir PRs;
  - leitura, para quem só vai usar.
- **Figma:** compartilhe o arquivo.
- **Catálogo:** o link do Storybook funciona com a conta do GitHub de quem tem acesso ao repositório.

> **Sobre proteger a `main`:** no GitHub gratuito, repositórios privados não têm regras que impedem alguém de mandar mudança direto para a `main`. Isso exige um plano pago ou uma organização. Sem isso, a regra "tudo por PR" fica combinada e escrita no CONTRIBUTING.

### 6. Facilite o primeiro dia

A mensagem mais simples que funciona para quem chega:

```
Te convidei para o repositório [link].
1. Aceite o convite do GitHub e o do Figma.
2. Clone o repositório e abra o Claude Code na pasta.
3. Peça: "Leia o README e o CONTRIBUTING e me guie no meu primeiro dia
   neste projeto."
```

Como a documentação está no repositório, o Claude da pessoa lê e guia. Você não precisa escrever um manual à parte.

### 7. Público ou privado?

- **Privado:** o design system carrega a identidade do produto, ou o código é estratégico.
- **Público:** quer contribuições de fora ou mostrar o trabalho.

Se for abrir, peça antes uma revisão do que está no histórico e escolha uma licença.

## Pedidos de exemplo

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

## Cuidados

- **Não espere estar perfeito.** Compartilhe com as pendências listadas. Quem chega ajuda a resolver.
- **A mensagem de boas-vindas deve ser curta.** A primeira versão que escrevemos ficou longa demais. A que funcionou tinha três passos.
- **Revise as permissões.** Escrita só para quem realmente vai abrir PRs.

---

[← Uma skill para o Claude](09-skill-do-claude.md) · [Próximo: Lições aprendidas →](11-licoes-aprendidas.md)
