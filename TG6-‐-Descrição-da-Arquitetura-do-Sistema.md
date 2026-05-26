## Arquitetura em Camadas

O sistema GymManager foi modelado utilizando uma arquitetura em camadas, visando separação de responsabilidades, baixo acoplamento e maior facilidade de manutenção. A camada de Interface é responsável pela interação com os usuários do sistema, disponibilizando telas e formulários para operações administrativas e acadêmicas.
A camada de Controle coordena o fluxo das operações do sistema, recebendo solicitações da interface e encaminhando o processamento adequado. A camada de Modelo representa as entidades principais do domínio do sistema, contendo regras de negócio e informações relacionadas aos alunos, professores, pagamentos, treinos e presenças. A camada de Persistência é responsável pelo acesso e manipulação dos dados armazenados.
Por fim, o Banco de Dados realiza o armazenamento persistente das informações utilizadas pelo sistema. O diagrama de pacotes representa a divisão arquitetural do sistema e a comunicação entre as camadas.

---

## Diagrama de Pacotes

<img alt="diagram" src="https://github.com/user-attachments/assets/f29c7fb2-75be-4f46-9364-93dc4042409c" />

---

## Integrante do Grupo
- Leonardo Fiori RA: 10736628
