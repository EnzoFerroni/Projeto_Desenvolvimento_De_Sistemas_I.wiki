# Diagrama de Classe de Domínio
**Cadastro**: O sistema permite que os usuários se registrem e criem um perfil. Isso pode envolver a entrada de detalhes pessoais e preferências.

**Usuário**: Uma vez cadastrados, os usuários podem interagir com o sistema de várias maneiras. Eles podem ser pacientes agendando consultas, médicos aceitando consultas ou atendentes facilitando o processo.

**Consulta**: Os usuários (pacientes) podem agendar consultas com médicos disponíveis. Detalhes da consulta, como data, hora e médico, seriam registrados aqui.

**Médico**: Os médicos podem aceitar consultas, verificar seus horários e possivelmente prescrever exames durante as consultas.

**Exame**: Se um exame for prescrito durante uma consulta, os detalhes seriam registrados aqui. Isso pode incluir o tipo de exame, a data em que foi prescrito e possivelmente quando e onde o exame será realizado.

**Atendente**: Os atendentes podem ajudar a facilitar o processo de agendamento, possivelmente verificando a disponibilidade do médico, ajudando os pacientes a encontrar um horário adequado ou lidando com quaisquer problemas ou perguntas que possam surgir.

As relações entre as classes (indicadas pelas linhas e números) mostram como as diferentes partes do sistema interagem entre si. Por exemplo, um usuário pode ter várias consultas (indicado por “1…*”), cada consulta é com um único médico (indicado por “1”) e assim por diante.

![image](https://github.com/EnzoFerroni/Projeto_Desenvolvimento_De_Sistemas_I/assets/125482399/7d963b51-b1a6-4b4b-8d83-e351c0d8b0bb)

