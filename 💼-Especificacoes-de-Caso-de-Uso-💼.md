<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/Banner5.png?raw=true" alt="logo"/>
</div> <br>



### UC001 - Contrata Serviço
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC001 |
| Atores | Cliente |
| Sumário | Cliente contrata um serviço por meio da utilização de filtros, efetuando um pagamento final para sua realização. |
| Complexidade | Média |
| Pré-condição | Sistema deve ter serviços registrados na base. |
| Pós-condição | Serviço agendado com sucesso, aguardando realização. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR |SISTEMA |
| ------------- | ------------- |
|1 - O ator especifica suas preferências de busca para um serviço como precificação, local e data| 2 - O sistema mostra para o ator os serviços com base nas preferências especificadas.
|3 - O ator seleciona o serviço desejado. | 4 - O Sistema exibe detalhes do serviço como data, local, Jobber e valores. |
|5 - O ator realiza uma proposta de serviço ao Jobber contratado. | 6 - O sistema notifica o contratado sobre a proposta .|
|| 7 - O Sistema notifica o ator sobre o aceite do serviço. |
|8 - O ator realiza o pagamento, confirmando o processo de contratação||

### UC002 - Realiza Reclamação
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC002 |
| Atores | Cliente, Jobber |
| Sumário | Tanto cliente quanto Jobber podem realizar/realizam uma abertura de reclamação com relação ao serviço associado. |
| Complexidade | Baixa |
| Pré-condição | Um serviço deve estar aberto ligando cliente e jobber em questão. |
| Pós-condição | Reclamação deve ser atendida e medidas tomadas. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator abre um chamado com relação a um serviço prestado | 2 - O sistema analisa o chamado e propõe uma resolução para o problema |
| 3 - Ator analisa a proposta de resolução, concordando com os termos | 4 - Sistema toma as medidas cabíveis e fecha o chamado |

### UC003 - Confirma Contratação
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC003 |
| Atores | Jobber |
| Sumário | Confirmar o aceite do serviço proposto por parte do Jobber |
| Complexidade | Baixa |
| Pré-condição | Sistema deve demonstrar ao Jobber a oferta/proposta de trabalho |
| Pós-condição | Serviço deve estar agendado, armazenado e marcando na agenda do Jobber |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema notifica Jobber sobre um novo contato iniciado |
|2 - Jobber confere as especificações do serviço como data, local e valor. | |
|3 - Jobber confirma o serviço | 4 - Sistema armazena a confirmação do agendamento, atualizando a agenda do Jobber e notificando o Cliente solicitante.|


### UC004 - Gerencia Agenda
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC004 |
| Atores | Jobber |
| Sumário | Jobber pode alterar sua agenda mesmo que não tenha nenhum trabalho para aquela data |
| Complexidade | Baixa |
| Pré-condição | Agenda deve ter dias livres |
| Pós-condição | Os dias livres escolhidos devem ser bloqueados |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao Jobber a sua agenda com datas livres e ocupados. |
| 2 - Jobber escolhe os dias que deseja bloquear, mesmo que não tenha nenhum serviço | 3 - Sistema armazena as datas escolhidas e agora as apresenta como datas bloqueadas para contratação.|