# Diagrama de Sequência Inicial
O diagrama de sequência inicial apresentado descreve o fluxo de eventos para agendar uma primeira consulta.

O processo começa com o usuário realizando o login no sistema. 

Se o login for válido, o usuário pode então agendar uma consulta.

O processo de agendamento de uma consulta consiste em três etapas principais:

Seleção da data: O usuário seleciona a data desejada para a consulta.

Seleção do horário: O usuário seleciona o horário desejado para a consulta.

Confirmação da consulta: O usuário confirma a consulta.

Se a data ou o horário selecionados estiverem disponíveis, o sistema agendará a consulta e retornará um código de confirmação.

### Usuário
•Realiza login no sistema (1)

•Seleciona a data (6)

•Informa a data (7)

•Seleciona o horário (10)

•Informa o horário (11)

•Confirma a consulta (17)


### Autenticador
•Valida o login (4)


### Consulta
•Valida a data (9)

•Valida o horário (13)

•Grava a consulta (19)


### Agenda
•Bloqueia a agenda (18)


### Alternativas
Se a data ou o horário selecionados estiverem indisponíveis, o processo é interrompido.

![DiagramaDeSequenciaTG4](https://github.com/EnzoFerroni/Projeto_Desenvolvimento_De_Sistemas_I/assets/125482399/3992deb3-e07e-4711-abf0-f4bc72dd509b)

