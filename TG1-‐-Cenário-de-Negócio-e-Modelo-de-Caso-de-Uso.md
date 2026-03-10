## Sistema: GymManager – Sistema de Gerenciamento de Academia

---

# 1. Cenário de Negócio / Concepção

## Problema ou oportunidade percebida
Pequenas academias frequentemente realizam o controle de alunos, pagamentos e presença por meio de planilhas ou anotações manuais. Esse método pode gerar erros, perda de informações e dificuldade na organização dos dados, além de tornar o acompanhamento dos alunos menos eficiente.

## Razão ou justificativa da demanda
Com o crescimento do número de alunos e da variedade de serviços oferecidos pelas academias, torna-se necessário utilizar um sistema que centralize e organize essas informações. Um sistema informatizado pode melhorar a gestão administrativa, reduzir erros e facilitar o acesso às informações importantes.

## Descrição do produto de software
O **GymManager** será um sistema de gerenciamento de academia que permitirá cadastrar alunos, controlar pagamentos de mensalidades, registrar presença e acompanhar os treinos de cada aluno. 

O objetivo do sistema é facilitar a administração da academia, melhorar a organização das informações e oferecer maior eficiência no controle das atividades realizadas.

## Clientes, usuários e envolvidos

### Clientes
- Proprietário da academia

### Usuários do sistema
- Recepcionista
- Professor
- Aluno

### Envolvidos / Impactados
- Administração da academia
- Funcionários
- Alunos

## Critérios de qualidade do produto

- **Usabilidade:** O sistema deve ser fácil de usar, permitindo que os usuários realizem suas tarefas sem dificuldade.
- **Desempenho:** As operações devem ser realizadas rapidamente, garantindo respostas rápidas do sistema.
- **Segurança:** Os dados dos alunos e da academia devem estar protegidos contra acessos não autorizados.
- **Disponibilidade:** O sistema deve estar acessível sempre que necessário para os usuários.
- **Confiabilidade:** As informações registradas devem ser corretas e consistentes.

---

# 2. Modelo de Caso de Uso

## Atores do sistema

- **Administrador / Recepcionista** – Responsável por gerenciar informações administrativas da academia.
- **Professor** – Responsável por acompanhar os alunos e registrar informações relacionadas aos treinos.
- **Aluno** – Usuário que consulta suas informações de treino e frequência.

---

## Casos de uso por ator

### Administrador / Recepcionista
- Cadastrar aluno
- Atualizar dados do aluno
- Registrar pagamento
- Consultar alunos

### Professor
- Registrar presença
- Visualizar alunos
- Acompanhar treinos

### Aluno
- Visualizar treino
- Consultar frequência

---

## Descrição resumida dos casos de uso

**Cadastrar aluno**  
Permite que o administrador registre um novo aluno no sistema.

**Registrar pagamento**  
Permite registrar o pagamento da mensalidade de um aluno.

**Registrar presença**  
Permite que o professor registre a presença do aluno na academia.

**Visualizar treino**  
Permite que o aluno consulte os treinos cadastrados para ele.

**Consultar frequência**  
Permite que o aluno visualize sua frequência de participação nas atividades da academia.

---

# Caso de Uso Detalhado (Caso Crítico)

## Caso de uso: Cadastrar aluno

**Ator principal:** Administrador / Recepcionista

**Descrição:**  
Este caso de uso permite cadastrar um novo aluno no sistema, registrando suas informações pessoais para que ele possa ser gerenciado pela academia.

### Fluxo principal

1. O administrador acessa o sistema.
2. O administrador seleciona a opção **"Cadastrar aluno"**.
3. O sistema apresenta um formulário de cadastro.
4. O administrador preenche os dados do aluno (nome, contato, data de matrícula, etc.).
5. O sistema valida as informações inseridas.
6. O sistema salva os dados do aluno no banco de dados.

### Resultado esperado

O aluno é cadastrado com sucesso e passa a constar na lista de alunos da academia.

---

# Diagrama de Caso de Uso

<img width="1920" height="1080" alt="Use Case Diagram Team Whiteboard in Blue Green Yellow Simple Colorful Style" src="https://github.com/user-attachments/assets/c96cdaff-1765-46e8-8927-8c26d2dd660c" />


---


# Integrantes do Grupo

- Leonardo Fiori  RA: 10736628
- Felipe Berti  RA: 10738105
