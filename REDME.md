# NavigationScreenChallenge

Projeto desenvolvido como desafio de estudo para a disciplina de **Android Kotlin Developer**, focado na implementação de fluxos de navegação entre telas utilizando **Jetpack Compose** e a biblioteca **Navigation**.

---

## Sobre o Projeto
O objetivo deste app é simular um portal de oportunidades de emprego. O sistema gerencia o estado da navegação entre quatro telas principais, garantindo que o usuário transite de forma fluida entre o menu principal, cadastro, perfil e visualização de currículo.

---

## Tecnologias Utilizadas
* **Kotlin**: Linguagem base do projeto.
* **Jetpack Compose**: Framework para construção de UI declarativa.
* **Navigation Compose**: Gerenciamento de rotas e pilha de telas (*Backstack*).
* **Material 3**: Design system moderno para componentes de interface.

---

## Estrutura de Telas e Rotas
O app utiliza uma arquitetura de navegação centralizada em um `NavHost`. Cada tela possui uma identidade visual única (Background Colors) para facilitar a orientação do usuário:

| Rota | Tela | Função | Cor de Destaque |
| :--- | :--- | :--- | :--- |
| `login` | **Cadastro** | Porta de entrada / Registro de novos candidatos. | Rosa (`#ED145B`) |
| `menu` | **Menu** | Hub central de acesso às demais áreas. | Azul (`#2C4EC7`) |
| `perfil` | **Perfil** | Visualização de dados do usuário logado. | Verde (`#329F6B`) |
| `curriculo` | **Currículo** | Área para anexar ou editar dados profissionais. | Cinza (`#A9A9A9`) |

---

## Como o Código foi Organizado

* **`MainActivity.kt`**: Contém o `NavHost` e o `navController`, definindo as rotas e o destino inicial (`startDestination`).
* **`screens/`**: Pacote dedicado para cada tela (`Composable`), garantindo a modularização e facilitando a manutenção do código.
* **`Scaffold`**: Componente utilizado para garantir que o conteúdo respeite as áreas seguras do sistema (*status bar* e *navigation bar*).

---
> **Nota de estudante de SI:** Este projeto visa aplicar conceitos de arquitetura limpa e separação de preocupações na interface Android.


---

## Demonstração dos Testes

Abaixo estão as capturas de tela realizadas durante os testes de navegação no emulador Android, demonstrando o fluxo entre as telas e a aplicação das cores de identificação.

<p align="center">
  <img src="images/img.png" width="200" title="Tela de Cadastro (Login)">
  <img src="images/img_1.png" width="200" title="Tela de Menu Central">
</p>
<p align="center">
  <img src="images/img_2.png" width="200" title="Tela de Perfil">
  <img src="images/img_3.png" width="200" title="Tela de Currículo">
</p>

---