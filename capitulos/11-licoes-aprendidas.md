# 11 · Lições aprendidas

O que faríamos igual, o que faríamos diferente e o que só aprendemos fazendo.

## O que funcionou

**Começar pelo Figma, com as variables antes de tudo.** Quando chegou a hora do código, os tokens já estavam organizados, e cada componente tinha um "contrato" claro. Passar para o código foi tradução, não invenção.

**Apoiar os componentes numa fundação sólida.** Usar a Base UI como referência de anatomia, estados, teclado e acessibilidade poupou dezenas de decisões e deu ao design system um comportamento já testado. O tempo foi para o que era só nosso: o visual.

**Documentar cada componente no próprio Figma.** O card "Doc — Nome" serviu ao time e ao Claude. Na fase de código, ele lia o card antes de escrever cada componente.

**Pedir opinião antes de pedir execução.** As decisões mais acertadas vieram de perguntas como "faz sentido?" e "qual a melhor forma?". O Claude explica as opções e recomenda, e você decide com informação.

**Trabalhar em lotes pequenos, um PR por vez.** Cada revisão cabia numa conversa. Quando algo dava errado, era fácil achar e desfazer.

**Guardar tudo em arquivos, não na conversa.** Regras no `CLAUDE.md`, etapas no roteiro, decisões num documento próprio. Conversas longas são resumidas e perdem detalhes. Os arquivos não.

**Separar o design system do produto.** Os componentes genéricos ficaram num pacote; as peças com textos e regras do produto ficaram no site. O design system continuou reaproveitável.

**Automatizar a conferência.** A verificação de regras, primeiro na skill e depois em cada PR, pega o que a revisão humana deixa passar: uma cor solta, um ícone inexistente.

**Mostrar em vez de descrever.** Selecionar no Figma e mandar print economizou muitas explicações.

## O que faríamos diferente

**Decidir o idioma dos nomes no primeiro dia.** Trocamos os nomes de componentes e propriedades para inglês no meio do projeto. Custou uma revisão de tudo.

**Ligar os estilos de texto às variables desde o começo.** Descobrimos numa auditoria que os estilos tinham valores fixos.

**Testar o tema claro a cada componente, não no fim.** Vários problemas de contraste (texto escuro sobre fundo escuro, badge ilegível) só apareceram depois.

**Cortar escopo mais cedo.** Desenhamos um aplicativo de computador inteiro e depois decidimos que ele ficava fora do projeto. Antes de começar uma frente nova, pergunte: "isso vai mesmo sair?".

**Revisar os espaçamentos enquanto cria, não depois.** Uma revisão geral de gaps e paddings encontrou dezenas de valores soltos. Teria sido mais barato pedir "tudo ligado às variables" em cada lote.

**Deixar o protótipo antigo de lado mais rápido.** Mantivemos duas versões da página inicial por um tempo "por segurança". Só gerou confusão até removermos a antiga.

## Sobre trabalhar com o Claude

- **Ele erra, e corrige rápido.** Os erros mais comuns foram de contexto, como menu de pessoa logada numa tela de cadastro ou documentação sobreposta. Aponte o erro com clareza e peça para ele procurar o mesmo problema em outros lugares.
- **Peça auditorias periódicas.** "Revise tudo e me diga o que não segue o padrão" encontra problemas que se acumularam sem ninguém ver.
- **Confirme antes de ações que não têm volta.** Merge, apagar coisas e publicar: o Claude pergunta, e é bom que pergunte.
- **Nunca cole senhas ou tokens na conversa.** Use os secrets do GitHub. Se um token aparecer num print, gere outro.
- **Limites de uso existem.** Em sessões longas, o limite pode chegar no meio do trabalho. Com o roteiro e as regras em arquivos, retomar depois é simples: "continue de onde parou".

## Quanto tempo levou

Do primeiro componente no Figma à versão 1.0 em código foram pouco mais de dez dias, com uma pessoa de design conduzindo e o Claude executando. A maior parte do tempo foi de revisão e decisão, não de construção. É aí que o seu olhar faz diferença.

---

[← Publicar e compartilhar](10-publicar-e-compartilhar.md) · [Voltar ao início](../README.md)
