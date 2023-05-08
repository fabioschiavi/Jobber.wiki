### UC001 - Contrata Serviço
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC001 |
| Atores | Cliente |
| Sumário | Cliente contrata um serviço por meio da utilização de filtros, efetuando um pagamento final. |
| Complexidade | Média |
| Pré-condição | Sistema deve ter serviços registrados na base. |
| Pós-condição | Serviço agendado com sucesso. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR |SISTEMA |
| ------------- | ------------- |
|1 - Especifica suas preferências de serviço.| 2 - Dispõe os serviços com base nas preferências.
|3 - Seleciona o serviço desejado. | 4 - Exibe detalhes do serviço como data local e valores. |
|5 - Realiza pagamento| 6 - Notifica o contratado sobre a solicitação de serviço.|
|| 7 - Notifica ator sobre o aceite do serviço.|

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
| 3 - Ator analisa a proposta de resolução, concordando com os termos | 3 - Sistema toma as medidas cabíveis e fecha o chamado |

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
| 1 -  |  |


### UC004 - Gerencia Agenda
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC004 |
| Atores | Jobber |
| Sumário | Jobber pode alterar sua agenda mesmo que não tenha nenhum trabalho para aquela data |
| Complexidade | Baixa |
| Pré-condição | Agenda deve ter ter dias livres |
| Pós-condição | Os dias livres escolhidos devem ser bloqueados |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Jobber |  |