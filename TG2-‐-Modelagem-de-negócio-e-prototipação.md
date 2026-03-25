## Modelo de Domínio

A modelagem de domínio do sistema GymManager foi elaborada com base nos casos de uso definidos na etapa anterior (TG1). Foram identificadas as principais entidades envolvidas no sistema, sendo elas: Aluno, Professor, Pagamento, Treino e Presença.

A entidade Aluno é central no sistema, pois está relacionada às demais entidades. Um aluno pode possuir múltiplos pagamentos, presenças e treinos associados. Já o Professor é responsável por acompanhar os alunos, estabelecendo uma relação de um para muitos.

A modelagem foi construída a partir da análise dos requisitos funcionais e dos casos de uso, buscando representar de forma clara e objetiva as relações entre os elementos do sistema.

O diagrama de domínio foi desenvolvido utilizando conceitos de modelagem orientada a objetos, com foco na identificação das entidades e seus relacionamentos.

### **Diagrama de Domínio**

![dominio](https://github.com/user-attachments/assets/c89d9448-33cb-49bb-b41d-532bcfd85a99)

---

# Prototipação

Este projeto apresenta o protótipo de alta fidelidade para um sistema de gestão de academias, desenvolvido no Figma com foco em experiência do usuário (UX) e interface moderna (Dark Mode).

🔗 Link do Protótipo (Figma)
> **Clique no link abaixo para visualizar o projeto completo:**
> [Visualizar Protótipo no Figma](https://www.figma.com/design/lnTad6ar5KlsLE1wrFEuxC/Trabalho?node-id=0-1&t=nsIhDf9LQ7A5waXs-1)
---

## Fluxo de Prototipação

### Surface Pro 8 - 1: Tela de Login e Perfil
A porta de entrada do sistema, focada na identificação do usuário e acesso.
* **Fundo (#121212):** Base em cinza grafite para um visual moderno e redução de fadiga ocular.
* **Quadrado Branco (Superior Esquerdo):** Espaço reservado para o **Logotipo** da academia.
* **Retângulo Amarelo (Esquerdo):** Espaço dedicado à **Foto da Unidade** (Fachada ou Interior).
* **Círculo Branco (Direita):** Avatar ou **Foto de Perfil** do usuário logado.
* **Retângulos Amarelos Longos (Direita):** Campos de entrada (*Inputs*) para preenchimento de **E-mail e Senha**.
* **Retângulo Amarelo Pequeno (Inferior):** Botão de ação principal para **"Entrar"** no sistema.

### Surface Pro 8 - 2: Dashboard (Painel Principal)
O centro de controle após o acesso, onde o administrador navega pelas funções principais do sistema.
* **Título "DASHBOARD":** Identificação clara da localização do usuário para facilitar a navegabilidade.
* **Retângulos Brancos (Direita):** Botões de navegação para funcionalidades como **"Cadastrar Aluno"** e **"Gerenciar Treinos"**.
* **Retângulo Laranja/Vermelho (Inferior):** Botão de ação crítica para **"Sair/Logout"**. A cor vibrante serve como um alerta visual para evitar cliques acidentais de saída.

### Surface Pro 8 - 3: Relatório de Alunos
Tela específica para visualização de dados e listagem de registros cadastrados.
* **Título "RELATÓRIO DE ALUNOS":** Indica que o usuário está na área de consulta de dados e métricas.
* **Retângulos Ciano (#00FFFF):** Representam os **Registros Individuais** de cada aluno (Nome, Plano e Status).
* **Estratégia de UX:** A cor ciano foi escolhida para diferenciar visualmente o que é um **Botão de Menu** (Página 2) do que é uma **Informação/Dado** (Página 3), otimizando a leitura rápida dos relatórios.


---


# Integrantes do Grupo

- Leonardo Fiori  RA: 10736628
- Felipe Berti  RA: 10738105
