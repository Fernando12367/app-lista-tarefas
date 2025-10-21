# Projeto: Aplicativo de Lista de Tarefas (To-Do List)

Este projeto é um trabalho acadêmico que documenta o processo de criação de um aplicativo de lista de tarefas (To-Do List), demonstrando a evolução desde a concepção visual (wireframe) até a implementação de um protótipo funcional em HTML e CSS.

## 1. Planejamento Visual (Wireframe)

O design inicial do aplicativo foi planejado através de um wireframe, que define o fluxo de navegação e a disposição dos elementos em cada tela.

![Wireframe do Aplicativo](imagem_wireframe.png)

## 2. Descrição do Aplicativo

### Objetivo
O objetivo do aplicativo é permitir que os usuários gerenciem suas tarefas diárias de forma simples e intuitiva, com uma interface limpa e focada na produtividade, simulando um ambiente de aplicativo móvel.

### Público-Alvo
Qualquer pessoa que precise organizar suas atividades, como estudantes, profissionais ou para uso pessoal.

### Funcionalidades Implementadas (Protótipo)
O protótipo atual inclui as seguintes telas e funcionalidades:

* **Tela de Login (`index.html`):** Página inicial para autenticação do usuário.
* **Tela de Lista de Tarefas (`lista-tarefas.html`):**
    * Visualização de todas as tarefas.
    * Filtros para exibir tarefas "Todas", "Concluídas" ou "Pendentes".
    * Botão de acesso rápido para "Nova Tarefa".
    * Acesso ao "Perfil" do usuário.
* **Tela de Nova Tarefa (`nova-tarefa.html`):**
    * Formulário para adicionar uma nova tarefa, incluindo nome, descrição, data, hora e nível de prioridade (baixa, média, alta).
* **Tela de Detalhe da Tarefa (`detalhe-tarefa.html`):**
    * Exibe todas as informações de uma tarefa específica.
    * Disponibiliza botões de ação: "Concluído", "Editar" e "Excluir".
* **Tela de Perfil (`perfil.html`):**
    * Menu de navegação para "Configurações", "Privacidade" e "Desempenho".
* **Tela de Desempenho (`desempenho.html`):**
    * Dashboard visual com estatísticas sobre tarefas concluídas vs. pendentes e um gráfico de produtividade semanal.

## 3. Tecnologias Utilizadas

Para transformar o wireframe em um protótipo funcional, foram utilizadas as seguintes tecnologias:

* **HTML5:** Para a estruturação semântica de todas as telas do aplicativo.
* **CSS3 (Puro e Tailwind CSS):** Para a estilização.
    * `style.css`: Contém os estilos base para a simulação da "moldura" do celular (`mobile-frame`) e cores primárias.
    * **Tailwind CSS:** Utilizado (via CDN) para a estilização rápida e responsiva dos componentes internos do aplicativo (botões, inputs, layout, etc.).
* **Lucide Icons:** Biblioteca de ícones (via CDN) usada para a iconografia do aplicativo (ícones de menu, usuário, setas, etc.).

## 4. Como Executar o Projeto

Como este é um protótipo front-end estático (HTML/CSS), não há necessidade de instalação de dependências ou servidores complexos.

1.  Clone este repositório para sua máquina local.
2.  Navegue até a pasta do projeto.
3.  Abra o arquivo `index.html` no seu navegador de preferência para iniciar o fluxo pela tela de login.