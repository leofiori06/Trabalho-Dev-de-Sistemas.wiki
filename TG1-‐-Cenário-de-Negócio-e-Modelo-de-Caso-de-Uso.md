## Sistema: GymManager – Sistema de Gerenciamento de Academia

---

## 1. Cenário de Negócio / Concepção

### Problema ou oportunidade percebida
Pequenas academias frequentemente realizam o controle de alunos, pagamentos e presença por meio de planilhas ou anotações manuais. Esse método gera erros, perda de informações e dificuldade na organização, tornando o acompanhamento dos alunos ineficiente.

### Razão ou justificativa da demanda
Com o aumento da base de clientes, é necessário centralizar as informações. Um sistema informatizado melhora a gestão administrativa, reduz falhas humanas e facilita o acesso rápido a dados financeiros e de treino.

### Descrição do produto de software
O *GymManager* é um sistema de gerenciamento para academias que permite o cadastro de alunos, controle de mensalidades, registro de presença e acompanhamento de treinos. O objetivo é oferecer eficiência administrativa e uma melhor organização para funcionários e alunos.

### Clientes, usuários e envolvidos
* *Clientes:* Proprietário da academia.
* *Usuários:* Recepcionista, Professor e Aluno.
* *Envolvidos:* Administração, funcionários e alunos.

### Critérios de qualidade do produto
* *Usabilidade:* Interface intuitiva para facilitar o uso diário.
* *Desempenho:* Respostas rápidas em consultas de banco de dados.
* *Segurança:* Controle de acesso por níveis de usuário (RLS).
* *Disponibilidade:* Acesso estável durante o horário de funcionamento.

---

## 2. Modelo de Caso de Uso

### Atores do sistema
* *Administrador / Recepcionista:* Gestão de cadastros e financeiro.
* *Professor:* Gestão de treinos e frequência.
* *Aluno:* Consulta de treinos e histórico.

### Descrição resumida dos casos de uso
* *Cadastrar Aluno:* O Administrador solicita a inclusão de um novo aluno informando os dados obrigatórios, o sistema valida as informações, armazena os dados no banco e apresenta uma mensagem de confirmação de sucesso.
* *Registrar Pagamento:* O Administrador informa os dados da transação financeira de um aluno, o sistema processa o recebimento, atualiza o status de inadimplência e exibe o comprovante na tela.
* *Registrar Presença:* O Professor seleciona o aluno e a data da aula, o sistema registra a entrada no histórico de frequência e atualiza o contador de aulas do aluno.
* *Visualizar Treino:* O Aluno acessa sua área restrita e solicita a ficha de exercícios, o sistema recupera o plano de treino atualizado pelo professor e o apresenta de forma organizada.
* *Consultar Frequência:* O Aluno solicita seu relatório de presença, o sistema consulta o histórico de registros e exibe a lista de datas e horários em que o aluno compareceu à academia.

---

## 3. Caso de Uso Detalhado (Caso Crítico)

| Item | Descrição |
| :--- | :--- |
| *Caso de Uso:* | *UC01 – Cadastrar Aluno* |
| *Ator Principal:* | Administrador / Recepcionista |
| *Prioridade:* | Alta |
| *Pré-condição:* | Usuário deve estar autenticado e com permissão de acesso. |
| *Pós-condição:* | Aluno cadastrado com sucesso no sistema e notificado. |

### Fluxo Principal
1. O Administrador acessa o módulo "Alunos" e clica em "Novo Cadastro".
2. O Sistema apresenta o formulário com campos de dados pessoais e de matrícula.
3. O Administrador preenche as informações e confirma a operação.
4. O Sistema valida se todos os campos obrigatórios foram preenchidos corretamente.
5. O Sistema verifica se o CPF já existe na base de dados.
6. O Sistema salva o registro no banco de dados.
7. O Sistema exibe a mensagem de sucesso: "Aluno cadastrado com sucesso!".
8. O Sistema aciona o fluxo alternativo de notificação por e-mail/push.

### Fluxos de Exceção
* *FE01 - Campos Obrigatórios Vazios:* Se o Administrador não preencher dados essenciais, o sistema impede o salvamento, destaca os campos vazios e exibe a mensagem: "Erro: Preencha todos os campos obrigatórios".
* *FE02 - Registro Duplicado:* Caso o CPF informado já possua cadastro, o sistema exibe: "Erro: Aluno já cadastrado no sistema" e retorna ao formulário para edição.

### Fluxo Alternativo
* *FA01 - Notificação de Cadastro:* Após a confirmação do salvamento, o sistema envia automaticamente uma notificação ao aluno informando que sua matrícula foi realizada e enviando suas credenciais de acesso.

---

# Diagrama de Caso de Uso

<img width="100%" alt="Use Case Diagram Team Whiteboard in Blue Green Yellow Simple Colorful Style" src="https://github.com/user-attachments/assets/c96cdaff-1765-46e8-8927-8c26d2dd660c" />


---


# Integrantes do Grupo

- Leonardo Fiori  RA: 10736628
- Felipe Berti  RA: 10738105
