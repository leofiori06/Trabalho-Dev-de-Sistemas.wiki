## Diagrama de Sequência

O diagrama de sequência foi desenvolvido com base no caso de uso principal do sistema GymManager: “Cadastrar Aluno”.

O objetivo do diagrama é representar a interação entre os objetos do sistema durante o processo de cadastro de um novo aluno, demonstrando a troca de mensagens entre interface, controle, entidades e persistência de dados.

## Diagrama
<img width="1376" height="768" alt="diagramasequencia" src="https://github.com/user-attachments/assets/d6ea1f5e-a6ba-437b-b9f9-01edf4c3d747" />

## Aplicação dos Padrões GRASP

Durante a elaboração do diagrama de sequência foram aplicados padrões GRASP para distribuir corretamente as responsabilidades entre os objetos do sistema.

O padrão *Controller* foi aplicado na classe AlunoController, responsável por receber as solicitações da interface e coordenar o fluxo do cadastro do aluno.

O padrão *Creator* foi utilizado no momento em que o AlunoController realiza a criação do objeto Aluno, pois possui as informações necessárias para sua instanciação.

Já o padrão *Information Expert* foi aplicado na entidade Aluno, responsável por armazenar e manipular as informações relacionadas ao aluno.

A utilização desses padrões contribui para melhor organização do sistema, reduzindo acoplamento e facilitando manutenção e evolução da aplicação.

## Integrantes do Grupo

- Leonardo Fiori RA: 10736628