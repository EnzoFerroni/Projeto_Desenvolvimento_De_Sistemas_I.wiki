# TG02 – Especificação do Caso de Uso

### Especificação de caso de uso
| Identificador | UC01 |
|:-|:-|
| Nome | Agendar Consulta |
| Atores | Usuário |
| Sumário | O usuário deve utilizar o sistema para agendar sua consulta informando a data e horário desejado |
| Pré-condição | O usuário deve estar logado |
| Pós-condição | A consulta foi agendada |
| Pontos de Inclusão | UC07 (Logar no Sistema) |
| Pontos de Extensão | UC06 (Avaliar Atendimento) |

### Fluxo Principal
| Ações do Ator | Ações do Sistema |
|:-|:-|
| 1. O Usuário clica no botão “Agendar Consulta” |  |
|  | 2. O Sistema mostra duas opções de agendamento de consultas: “Primeira Consulta” e “Retorno” |
| 3. O Usuário escolhe a opção que deseja clicando na opção |  |
|  | 4. O Sistema solicita a data desejada para agendamento |
| 5. O Usuário selecionada a data desejada |  |
|  | 6. Sistema valida a data |
|  | 7. Sistema informa os horários disponíveis para a data informada |
| 8. O Usuário seleciona o horário desejado |  |
|  | 9. Sistema valida o horário |
|  | 10. Sistema informa dados do paciente e da consulta |
| 11. O Usuário confirma a consulta |  |
|  | 12. Sistema grava o agendamento |

### Fluxo Alternativo 1: A opção selecionada é "Primeira Consulta" 
| Ações do Ator | Ações do Sistema |
|:-|:-|
|  | 3.1.1. O Sistema apresenta documentos necessários que o Usuário deve levar para a realização da primeira consulta (RG, carteira do plano de saúde, etc.) e o valor da consulta |
| 3.1.2. O Usuário confirma as informações |  |
|  | 3.1.3. O Sistema volta ao passo 4 do fluxo principal |

### Fluxo Alternativo 2: A opção selecionada é "Retorno"
| Ações do Ator | Ações do Sistema |
|:-|:-|
|  | 3.2.1. O Sistema solicita que o Usuário selecione o médico que o atendeu na última consulta |
| 3.2.2. O Usuário seleciona o médico que realizou o atendimento na última consulta |  |
|  | 3.2.3. O Sistema apresenta documentos necessários que o Usuário deve levar para a realização da consulta de retorno (exames externos, por exemplo) e o valor da consulta |
| 3.2.4. O Usuário confirma as informações |  |
|  | 3.2.5. O Sistema volta ao passo 4 do fluxo principal |

### Fluxo de Exceção 1: Data indisponível
| No passo 6, caso a data informada pelo usuário não possua horários de atendimento disponíveis, o sistema apresenta mensagem (‘Data inválida. Sem horários disponíveis. Selecione outro dia.') |
|:-|