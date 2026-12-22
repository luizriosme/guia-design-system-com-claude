# Checklist

Para acompanhar o seu projeto do começo ao fim. Copie para um documento seu e vá marcando.

## 0 · Antes de começar
- [ ] Claude com o Claude Code instalado
- [ ] Conector do Figma ligado e testado
- [ ] Contas no GitHub, no Figma e no Chromatic

## 1 · Planejar
- [ ] Tecnologia dos componentes decidida
- [ ] Fundação dos componentes escolhida (Base UI ou outra referência)
- [ ] Idioma dos nomes técnicos decidido (e da documentação)
- [ ] Regra de nomes Figma → código definida
- [ ] Temas previstos (claro, escuro, datas, marcas)
- [ ] Biblioteca de ícones escolhida
- [ ] Mínimo de acessibilidade definido
- [ ] O que fica fora do projeto, escrito
- [ ] Regras guardadas (memória do Claude e, depois, `CLAUDE.md`)

## 2 · Fundação no Figma
- [ ] Variables primitivas e semânticas
- [ ] Espaçamento, raio, tipografia e sombra
- [ ] Modos de tema (Dark e Light, e os outros previstos)
- [ ] Estilos de texto ligados às variables
- [ ] Biblioteca de ícones no arquivo, por categoria
- [ ] Páginas do arquivo organizadas

## 3 · Componentes
- [ ] Inventário a partir da Base UI, mais os componentes do produto
- [ ] Ordem de construção aprovada
- [ ] Variantes, tamanhos e todos os estados (com foco)
- [ ] Tudo ligado às variables
- [ ] Card "Doc — Nome" em cada componente, com o link da referência
- [ ] Componentes organizados em seções
- [ ] Auditoria geral feita

## 4 · Telas
- [ ] Telas mapeadas e ordem definida
- [ ] Componentes do produto separados dos do design system
- [ ] Desktop e celular
- [ ] Estados: logado, não logado, erro, vazio, carregando
- [ ] Páginas de erro, manutenção e legais
- [ ] Protótipo navegável
- [ ] Assets: logos, ícones de app, perfis, capas, imagem de compartilhamento

## 5 · Código
- [ ] Repositório criado (privado)
- [ ] Roteiro em `docs/roadmap.md`
- [ ] `CLAUDE.md` com as regras
- [ ] Tokens em JSON, CSS gerado por script
- [ ] Ícones em código
- [ ] Componentes em lotes, cada um com código, story e README, seguindo a anatomia e o teclado da referência

## 6 · Catálogo
- [ ] Storybook com todas as stories e troca de tema
- [ ] Projeto no Chromatic e secret no GitHub
- [ ] Workflow de revisão visual nos PRs

## 7 · Telas em código
- [ ] Base do site (servidor local, esqueleto, peças, dados de exemplo)
- [ ] Páginas por seção, um PR por seção
- [ ] Eventos e dados separados para o back-end
- [ ] Título, descrição, imagem de compartilhamento, ícones, `llms.txt`
- [ ] Auditoria de todas as páginas

## 8 · Redes sociais
- [ ] Modelos para cada rede e formato
- [ ] Peças em código e exportação em PNG
- [ ] Seção no catálogo

## 9 · Skill
- [ ] Skill no repositório
- [ ] Catálogos gerados automaticamente
- [ ] Conferência de regras
- [ ] Testes com e sem a skill
- [ ] Guia de uso

## 10 · Publicar
- [ ] Revisão "pronto para compartilhar"
- [ ] Documentação revisada (README, CONTRIBUTING, roteiro, decisões, CHANGELOG)
- [ ] Conferência automática em cada PR
- [ ] Versão 1.0, tag e release
- [ ] Time convidado (GitHub e Figma)
- [ ] Mensagem de boas-vindas enviada
