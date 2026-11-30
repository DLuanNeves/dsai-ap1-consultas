# Evolução do Projeto: Missões e Conquistas (Spec 014)

Este documento serve como evidência do nosso trabalho na AP2. Mostramos o "Antes" (projeto herdado) e o "Depois" (nossa implementação).

## 1. O "Antes" (Projeto Herdado)
No projeto original, as missões e conquistas no perfil do jogador eram **dados estáticos**. O progresso não avançava com as partidas, e o banco de dados não era atualizado.

**Evidência visual (Antes):**
*(Cole aqui o print do perfil do jogo original, mostrando as missões com dados de exemplo)*

## 2. O que construímos
Implementamos a funcionalidade completa de Missões e Conquistas:
*   **Catálogo Inteligente:** 17 missões diferentes (vencer, capturar baterias, subir no ranking).
*   **Sorteio Diário:** O sistema sorteia 3 missões por dia, baseado na data (para não mudar a cada refresh).
*   **Persistência no Banco:** O progresso real é salvo na tabela `progresso_missoes` do SQLite.
*   **Padrão Strategy:** O `AtualizadorDeMissoes` processa a partida e sabe exatamente qual regra aplicar (ex: se for de vitória, só avança se o jogador vencer).

## 3. O "Depois" (Nossa Evolução)
Agora, ao terminar uma partida, o sistema calcula o resultado, atualiza o progresso real no banco de dados e, ao acessar o perfil, o jogador vê as suas missões avançando.

**Evidência visual (Depois):**
*(Cole aqui o print do seu jogo no Render, mostrando o perfil com o progresso real)*

## 4. Qualidade e Testes
O projeto conta com **165 testes automatizados** (pytest) que garantem a integridade das regras de negócio, do catálogo de missões e da persistência no banco.
