# Diagrama de Classe de Projeto
O diagrama de classe de projeto apresentado mostra a estrutura de classes para um sistema de agendamento de consultas médicas. O diagrama é baseado no MVC (Model-View-Controller), com as seguintes classes:

* **iConsulta:** Interface que representa a view. Essa interface define os métodos que a view deve implementar para interagir com o usuário.
* **ConsultaController:** Classe que representa o controller. Essa classe é responsável por receber as entradas do usuário, validar os dados e chamar os métodos apropriados dos modelos.

* **Consulta:** Classe que representa o modelo. Essa classe armazena os dados da consulta, como a data, o horário, o médico e a descrição.
* **Agenda:** Classe que representa o modelo. Essa classe armazena os horários disponíveis para consultas.

O diagrama mostra que a interface "iConsulta" é responsável por solicitar as informações necessárias ao usuário para agendar uma consulta. Essas informações incluem a data, o horário, o médico e a descrição da consulta.

A classe "ConsultaController" recebe as informações do usuário da interface "iConsulta" e as valida. Se as informações forem válidas, o "ConsultaController" passa as informações para a classe "Consulta". A classe "Consulta" então armazena as informações da consulta.

Se as informações forem válidas, o "ConsultaController" também solicita ao usuário uma confirmação da consulta. Se o usuário confirmar a consulta, o "ConsultaController" bloqueia o horário da consulta na agenda e grava a consulta.

O diagrama também mostra que a classe "Agenda" é responsável por armazenar os horários disponíveis para consultas. O "ConsultaController" consulta a classe "Agenda" para verificar se o horário solicitado pelo usuário está disponível.

![TG6 - Diagrama de Classe de Projeto](https://github.com/EnzoFerroni/Projeto_Desenvolvimento_De_Sistemas_I/assets/125482399/f6a198ce-3ab8-45d1-a67d-2dbd5b35cbe4)
