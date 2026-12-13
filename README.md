# 🔢 Sudoku Tech

> **// CALIBRAGEM DA MATRIZ 9×9**

Um jogo de Sudoku completo com estética cyberpunk/tecnológica, construído em um único arquivo HTML, CSS e JavaScript puro, sem dependências externas. O jogo conta com gerador automático de tabuleiros com solução única garantida, sistema de salvamento contínuo e áudio sintetizado em tempo real.

---

## ✨ Funcionalidades

- **Gerador de Tabuleiros Inteligente:**
  - Cria grades 9×9 aleatórias usando algoritmo de *backtracking* otimizado (priorizando células com menos candidatos).
  - Garante matematicamente que cada tabuleiro gerado possua **apenas uma solução única**.
- **Três Níveis de Dificuldade:**
  - **Fácil:** 40 pistas iniciais
  - **Médio:** 32 pistas iniciais
  - **Difícil:** 25 pistas iniciais
- **Ferramentas de Auxílio ao Jogador:**
  - **Modo Notas (Rascunho):** Permite anotar múltiplos candidatos (1 a 9) dentro de uma mesma célula, com limpeza automática das notas na linha, coluna e bloco ao acertar um número.
  - **Desfazer:** Histórico de até 200 jogadas para reverter preenchimentos ou anotações.
  - **Dicas:** Preenche automaticamente a célula selecionada (ou a próxima vazia/incorreta) com o valor correto.
  - **Verificação de Erros:** Destaca conflitos imediatos e números incorretos em tempo real (pode ser ativado ou desativado a qualquer momento).
  - **Destaque Visual:** Realça a linha, coluna e quadrante 3×3 da célula selecionada, além de destacar todas as ocorrências do mesmo número no tabuleiro e exibir quantos dígitos faltam de cada número.
- **Persistência e Recordes (`localStorage`):**
  - **Salvamento Automático:** Salva o progresso da partida atual a cada jogada e segundo, permitindo retomar exatamente de onde parou ao recarregar a página.
  - **Sistema de Recordes:** Registra o menor tempo de conclusão por nível de dificuldade (válido para partidas concluídas sem o uso de dicas).
  - **Cronômetro Inteligente:** Pausa automaticamente quando a aba do navegador fica inativa.
- **Áudio Procedimental (Web Audio API):**
  - Trilha sonora ambiente calma (projetada para não atrapalhar a concentração) e efeitos sonoros gerados via código, sem arquivos de áudio externos.
  - Controles independentes para ligar/desligar música e efeitos, com preferências salvas.
- **Visual e Acessibilidade:**
  - Fundo animado em `<canvas>` com trilhas de circuitos eletrônicos e pulsos de dados.
  - Suporte completo a navegação por teclado, leitores de tela (`aria-label`, `aria-pressed`, `role="status"`) e respeito à configuração do sistema para redução de movimento (`prefers-reduced-motion`).

---

## ⌨️ Controles e Atalhos

Além do uso via mouse ou toque na tela, o jogo suporta os seguintes atalhos de teclado:

| Tecla | Ação |
| :--- | :--- |
| **`1` – `9`** | Preenche a célula selecionada (ou alterna nota, se o modo Notas estiver ativo) |
| **Setas direcionais** | Move a seleção pelo tabuleiro |
| **`Backspace` / `Delete` / `0`** | Apaga o número ou as notas da célula selecionada |
| **`N`** | Ativa ou desativa o **Modo Notas** |
| **`Ctrl + Z` / `Cmd + Z`** | Desfaz a última jogada |

---

## 🚀 Como Executar

Por ser uma aplicação autocontida (zero dependências), basta:

1. Baixar ou clonar o arquivo `index.html`.
2. Abrir o arquivo diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
