[18:49, 31/03/2026] Leo Fiori: ## Sistema: GymManager – Sistema de Gerenciamento de Academia

---

## 1. Introdução
Este documento apresenta a especificação de requisitos do sistema *GymManager*, com base nos artefatos produzidos nas etapas anteriores (TG1 e TG2). São descritos os requisitos funcionais, não funcionais e as regras de negócio, garantindo uma visão completa do comportamento esperado do sistema.

---

## 2. Requisitos Funcionais (RF)
Os requisitos funcionais descrevem as ações que o sistema deve realizar, com base nos casos de uso identificados.

| ID | Requisito | Descrição |
| :--- | :--- | :--- |
| *RF01* | *Manter Alunos* | O sistema deve permitir que o Administrador cadastre, atualize e consulte dados dos alunos. |
| *R…
[19:01, 31/03/2026] Leo Fiori: # TG3 - Levantamento e Especificação de Requisitos

## Histórico de Revisões
| Versão | Data | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 1.0 | 31/03/2026 | Levantamento e Especificação Inicial (Pós-TG1 e TG2) | Leonardo e Felipe |

---

## 1. Introdução
Este documento reúne os requisitos suplementares do sistema *GymManager*, ou seja, aqueles que não estão detalhados nos casos de uso, incluindo aspectos de qualidade, segurança e regras de negócio.

---

## 2. Funcional (Casos de Uso Resumidos)
Os requisitos funcionais descrevem as ações fundamentais do sistema, conforme os processos de negócio mapeados:

* *Cadastrar Aluno:* O Administrador realiza o cadastro de um aluno e o sistema valida e armazena os dados.
* *Gerenciar Professor:* O Administrador registra professores e o sistema armazena suas especialidades.
* *Registrar Pagamento:* O Administrador informa o pagamento e o sistema atualiza o status financeiro do aluno.
* *Prescrever Treino:* O Professor define o treino e o sistema armazena e associa ao aluno.
* *Controlar Presença:* O Professor registra a presença e o sistema atualiza o histórico do aluno.

---

## 3. Segurança
* *Autenticação:* Toda utilização do sistema requer autenticação prévia (Login e Senha).
* *Níveis de Acesso:* Usuários da gerência possuem permissões estendidas, enquanto alunos acessam apenas suas informações.
* *Política de Senhas:* O sistema deve solicitar periodicamente a atualização de senha para usuários administrativos.
* *Autenticação em Dois Fatores:* Usuários da gerência devem realizar autenticação utilizando duplo fator de verificação.

---

## 4. Usabilidade (Fatores Humanos)
* *Visibilidade:* O recepcionista deve visualizar o status do aluno (Ativo/Inativo) de forma clara.
* *Acessibilidade:* A interface deve evitar problemas para usuários com daltonismo.
* *Simplicidade:* O fluxo de cadastro deve permitir conclusão em até 2 minutos.

---

## 5. Confiabilidade (Facilidade de Recuperação)
* *Resiliência:* Em caso de falha de conexão, o sistema deve tentar recuperar a operação antes de descartá-la.
* *Integridade:* O sistema deve garantir que operações incompletas não alterem dados incorretamente.

---

## 6. Desempenho
* *Tempo de Resposta:* O sistema deve responder em até 2 segundos na maioria das operações.
* *Concorrência:* O sistema deve suportar múltiplos acessos simultâneos sem perda significativa de desempenho.

---

## 7. Regras de Negócio (RN)
* *RN01 (Unicidade):* O CPF do aluno deve ser único no sistema.
* *RN02 (Inadimplência):* Atrasos superiores a 15 dias tornam o aluno inativo.
* *RN03 (Responsabilidade Técnica):* Todo treino deve estar vinculado a um professor.
* *RN04 (Frequência):* Apenas um registro de presença por aluno a cada 24 horas.

---

## 8. Levantamento Colaborativo
Os requisitos foram definidos com base nos artefatos das etapas anteriores (TG1 e TG2) e refinados por meio de discussão entre os integrantes do grupo.

---

## Integrantes do Grupo
- Leonardo Fiori  RA: 10736628
- Felipe Berti  RA: 10738105