# 🧍‍♂️ Projeto 2D - Movimento e Pulo (Unity)

### 👨‍💻 Desenvolvido por: Rafael  
### 🧩 Motor: Unity 2022.x  
### 💻 Linguagem: C#

---

## 🧠 Descrição

Este projeto é um **protótipo de movimentação básica em 2D**, desenvolvido na Unity utilizando o **novo Input System**.  
O objetivo é testar o controle do personagem com física realista, permitindo **andar para a esquerda/direita e pular** com detecção de solo.

O código foi implementado com **C# e Rigidbody2D**, servindo como base para futuros jogos de plataforma, ação ou RPG.

---

## 🎮 Mecânicas Implementadas

- ✅ Movimento lateral (andar para esquerda e direita)  
- ✅ Pulo com tecla **Espaço**  
- ✅ Detecção de chão com `groundCheck`  
- ✅ Física 2D realista (usando `Rigidbody2D`)  
- ✅ Compatível com o **Novo Input System**  

---

## 🧰 Tecnologias Utilizadas

| Ferramenta | Função |
|-------------|--------|
| **Unity 2022.x** | Motor de desenvolvimento |
| **C#** | Linguagem de script |
| **Rigidbody2D / Collider2D** | Movimento e colisão |
| **Input System** | Captura de comandos do jogador |
| **Tilemap** | (Opcional) Criação do cenário 2D |

---

## 🧩 Estrutura do Projeto

Assets/
├── Scripts/
│ └── Player.cs # Script principal do jogador
├── Sprites/ # Imagens e animações
├── Scenes/
│ └── MainScene.unity # Cena principal do jogo
└── Prefabs/ # Prefabs do jogador e chão

yaml
Copiar código

---

## 🕹️ Controles

| Ação | Tecla |
|------|--------|
| Mover para a direita | → (Seta Direita) |
| Mover para a esquerda | ← (Seta Esquerda) |
| Pular | Espaço |

---

## ⚙️ Como Executar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/seuusuario/movimento-2d-unity.git
Abra o projeto na Unity (versão 2022.x ou superior).

Abra a cena principal:

swift
Copiar código
Assets/Scenes/MainScene.unity
Pressione ▶️ Play para testar.

🎯 Objetivo Educacional
Este projeto foi desenvolvido com foco em:

Praticar C# na Unity

Compreender o uso do novo Input System

Aplicar física 2D e colisões

Servir como base para jogos de plataforma

📜 Licença
Este projeto é de uso acadêmico e livre para estudo e modificação.