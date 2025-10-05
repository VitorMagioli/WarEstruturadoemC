# 🎲 WAR-C: Um Jogo de Estratégia em C

Este repositório contém a implementação de um jogo de estratégia por turnos, inspirado no clássico jogo de tabuleiro *War* (*Risk*), desenvolvido inteiramente na linguagem C como uma aplicação de console. Este projeto serve como um exercício prático para explorar conceitos fundamentais da programação, como estruturas de dados, gerenciamento dinâmico de memória, modularização e manipulação de arquivos.

O jogo permite que múltiplos jogadores cadastrem exércitos, definam um mapa de territórios e batalhem pelo domínio global, cada um com um objetivo secreto para alcançar a vitória.

## 🚀 Funcionalidades

- **Setup Dinâmico:** O número de jogadores e a quantidade de territórios no mapa são definidos pelo usuário no início de cada partida.
- **Cadastro Interativo:** Jogadores e territórios são cadastrados através de um menu interativo, permitindo a criação de cenários personalizados.
- **Sistema de Turnos:** O jogo alterna automaticamente entre os jogadores, indicando claramente de quem é a vez de jogar.
- **Mecânica de Combate:** A função de ataque simula uma batalha através de rolagens de dados (`rand()`), com regras de vitória, derrota e conquista de territórios.
- **Sistema de Missões Secretas:** Cada jogador recebe uma missão secreta aleatória no início do jogo, e o sistema verifica automaticamente a cada turno se algum jogador cumpriu seu objetivo.
- **Gerenciamento de Memória:** Todo o mapa e os dados dos jogadores (incluindo missões) são alocados dinamicamente (`malloc`/`calloc`), e toda a memória é devidamente liberada (`free`) ao final do jogo.
- **Código Modular:** O projeto é organizado em funções específicas para cada responsabilidade (atacar, verificar missão, cadastrar jogadores, etc.), visando um código limpo e de fácil manutenção.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** C (Padrão C99/C11)
- **Bibliotecas Padrão:** `stdio.h`, `stdlib.h`, `string.h`, `time.h`, `locale.h`
- **Compilador:** Desenvolvido e testado com GCC.

## ⚙️ Como Compilar e Executar

Para compilar e executar o projeto, você precisará de um compilador C (como o GCC) instalado.

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
    cd SEU-REPOSITORIO
    ```

2.  **Compile o código:**
    Use o seguinte comando no seu terminal:
    ```bash
    gcc war.c -o war
    ```

3.  **Execute o jogo:**
    - No Windows:
      ```bash
      war.exe
      ```
    - No Linux ou macOS:
      ```bash
      ./war
      ```

## 🎮 Como Jogar

1.  Execute o programa.
2.  Informe o número de jogadores e cadastre o nome e a cor de cada um. Sua missão secreta será revelada.
3.  Informe o número total de territórios que o mapa terá.
4.  Use a opção **1. Cadastrar Território** para criar cada território, definindo seu nome, cor inicial e tropas.
5.  Após o mapa estar pronto, use as opções do menu para **Atacar**, **Passar o turno** ou **Listar territórios**.
6.  O jogo termina quando um jogador cumpre sua missão secreta!

---
*Projeto desenvolvido por Vitor Magioli Barbosa - 2025*
