## 1. Modelo de Domínio (UML Conceitual)

A modelagem de domínio do sistema *GymManager* foi elaborada com base nos casos de uso definidos na etapa anterior (TG1). A partir dessa análise, foram identificadas as principais entidades do sistema: *Aluno, Professor, Pagamento, Treino e Presença*.

A entidade *Aluno* é central no sistema, pois se relaciona com as demais entidades. Um aluno pode possuir múltiplos pagamentos, registros de presença e treinos associados. A entidade *Professor* está relacionada aos alunos por meio de uma associação de um para muitos, sendo responsável pelo acompanhamento e orientação dos treinos.

As entidades *Pagamento, **Treino* e *Presença* foram definidas com base nas interações descritas nos casos de uso, representando respectivamente o controle financeiro, a definição de atividades físicas e o registro de frequência dos alunos.

O diagrama foi construído seguindo os conceitos de *UML Conceitual*, com foco na representação das entidades e seus relacionamentos, sem incluir detalhes de implementação. Dessa forma, foram removidos elementos técnicos como identificadores (IDs) e evitado o uso de notações de banco de dados.

Além disso, foram utilizadas apenas associações simples entre as entidades, sem o uso de setas de navegabilidade, e adotada a notação de multiplicidade padrão da UML (por exemplo, 1 e *).

### **Diagrama de Domínio**

![modelodedominio](https://github.com/user-attachments/assets/7dd3f628-1e32-4ebb-8771-25d0de238faf)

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
