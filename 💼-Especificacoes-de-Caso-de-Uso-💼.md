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


### UC PARA MODEL. SOFT. ORIENT. a OBJ.

### UCO 01 - Cadastrar Conta Cliente
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 01 |
| Atores | Contratante |
| Sumário | O contratante pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 2 - Ator informa os dados necessários no formulário apresentado e confirma.| 3 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
| 4 - Ator confirma o e-mail. | 5 - Sistema libera funções de contratação para o usuário. |

### UCO 02 - Cadastrar Conta Jobber/Prestador
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 02 |
| Atores | Jobber/Prestador |
| Sumário | O prestador pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Média |
| Pré-condição | Sistema deve conter página de cadastro específica com campos de identificação. |
| Pós-condição | A conta deve ser capaz de configurar serviços, agendas e aceitar propostas de serviço e pagamentos |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 2 - Ator informa os dados necessários no formulário apresentado e confirma.| 3 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
| 4 - Ator confirma o e-mail. | 5 - Sistema libera funções de serviço para o usuário. |


### UCO 03 - CLIENTE CONTRATA SERVIÇO
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 03 |
| Atores | Contratante |
| Sumário | Cliente contrata um serviço por meio da utilização de filtros, efetuando um pagamento final para sua realização. |
| Complexidade | Média |
| Pré-condição | Sistema deve ter serviços registrados na base. |
| Pós-condição | Serviço deve ser agendado com sucesso, aguardando realização. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 01 |

| ATOR |SISTEMA |
| ------------- | ------------- |
|1 - O ator especifica suas preferências de busca para um serviço como precificação, local e data| 2 - O sistema mostra para o ator os serviços com base nas preferências especificadas.
|3 - O ator seleciona o serviço desejado. | 4 - O Sistema exibe detalhes do serviço como data, local, Jobber e valores. |
|5 - O ator realiza uma proposta de serviço ao Jobber contratado. | 6 - O sistema notifica o contratado sobre a proposta .|
|| 7 - O Sistema notifica o ator sobre o aceite do serviço. |
|8 - O ator realiza o pagamento, confirmando o processo de contratação||


### UCO 04 - REALIZAR RECLAMAÇÃO
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO04 |
| Atores | Contratante |
| Sumário | O contratante pode, através do sistema, realizar um chamado. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro de chamados e contratante deve ter contratado um serviço. |
| Pós-condição | Chamado deve ser registrado e atendido condizentemente. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 01, UCO 03 |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao contratante opção para realizar um chamado. |
| 2 - Ator preenche o formulário com as reclamações, sugestões ou necessidades.| 3 - Sistema analisa e realiza a devolutiva do chamado.|
| 4 - Ator responde com satisfação ou não responde por um período X de dias corridos. | 5 - Sistema fecha chamado. |


### UCO 05 - Prestador Confirma Contratação
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 05 |
| Atores | Jobber/Prestador |
| Sumário | Confirmar o aceite do serviço proposto por parte do Jobber |
| Complexidade | Baixa |
| Pré-condição | Sistema deve demonstrar ao Jobber a oferta/proposta de trabalho |
| Pós-condição | Serviço deve estar agendado, armazenado e marcando na agenda do Jobber |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 02, UCO 03|

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema notifica ator sobre um novo contato iniciado |
|2 - ator confere as especificações do serviço como data, local e valor. | |
|3 - ator confirma o serviço | 4 - Sistema armazena a confirmação do agendamento, atualizando a agenda do ator e notificando o Cliente solicitante.|


### UCO 06 - Contratante Realiza Pagamento
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 05 |
| Atores | Jobber/Prestador |
| Sumário | Cliente realiza o pagamento do serviço como confirmação final da contratação |
| Complexidade | Alta |
| Pré-condição | Serviço deve estar em estado de "aguardando pagamento", com prestador tendo confirmado disponibilidade. |
| Pós-condição | Serviço deve passar para "pago, aguardando realização" |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 01, UCO 05|

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema notifica ator sobre a confirmação da disponibilidade do prestador.|
|2 - ator realiza o pagamento na plataforma do sistema da forma que deseja. | 3 - Sistema não passa o pagamento diretamente para o prestador, aguardando confirmação da conclusão do serviço para isso. |


### UCO 07 - Prestador Gerencia Agenda
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO -7 |
| Atores | Jobber/Prestador |
| Sumário | Jobber pode checar e alterar sua agenda, mesmo que não tenha nenhum trabalho para aquela data. |
| Complexidade | Baixa |
| Pré-condição | Agenda deve ter dias livres |
| Pós-condição | Os dias livres escolhidos devem ser bloqueados |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 02 |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao ator a sua agenda com datas e horários livres e ocupados. |
| 2 - ator escolhe os dias e horários que deseja bloquear, mesmo que não tenha nenhum serviço | 3 - Sistema armazena as datas escolhidas e agora as apresenta como datas bloqueadas para contratação.|


### UCO 08 - Prestador Cadastra um Serviço
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 08 |
| Atores | Jobber/Prestador |
| Sumário | Jobber pode cadastrar um serviço |
| Complexidade | Baixa |
| Pré-condição | Jobber deve ter pré-cadastro na plataforma |
| Pós-condição | O serviço e suas especificações dever ser armazenados no sistema. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 02 |

| ATOR | SISTEMA |
| -------------- | ----------- |
| | 1 - Sistema apresenta ao ator campo para cadastro de serviço. |
| 2 - Ator preenche o formulário com os dados necessários, como tipo de serviço, valores, descrições, imagens, região de atuação etc. | 3 - Sistema armazena o novo serviço cadastrado, apresentando-o nas buscas de possíveis contratantes.|