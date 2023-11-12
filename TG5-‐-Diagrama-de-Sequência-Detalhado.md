# Diagrama de Sequência Detalhado
O diagrama de sequência detalhado apresentado mostra o fluxo de eventos para o processo de agendar uma primeira consulta. O diagrama é baseado no MVC (Model-View-Controller), com o "iConsulta" representando a view, o "ConsultaController" representando o controller e o "Consulta" e o "Agenda" representando os modelos.

O processo começa com o usuário informando a data da consulta ao "iConsulta". O "iConsulta" então passa essa data para o "ConsultaController". O "ConsultaController" valida a data e, se ela for válida, a passa para o modelo "Consulta". O modelo "Consulta" então armazena a data.

Se a data for válida, o "iConsulta" solicita ao usuário o horário da consulta. O usuário informa o horário ao "iConsulta". O "iConsulta" então passa esse horário para o "ConsultaController". O "ConsultaController" valida o horário e, se ele for válido, a passa para o modelo "Consulta". O modelo "Consulta" então armazena o horário.

Se o horário for válido, o "ConsultaController" solicita os dados do usuário ao modelo "Usuário" que já estão armazenados por conta do login. O "ConsultaController" armazena os dados do usuário.

Em seguida, o usuário confirma a consulta. O "iConsulta" passa essa confirmação para o "ConsultaController". O "ConsultaController" bloqueia o horário da consulta na agenda e grava a consulta.

![TG5 - Diagrama de Sequência Detalhado](https://github.com/EnzoFerroni/Projeto_Desenvolvimento_De_Sistemas_I/assets/125482399/77626827-4673-46e7-ab44-64d98b34faef)
