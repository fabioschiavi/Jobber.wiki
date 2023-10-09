## Conceito do  Negócio
<div style="allign:center; height:20%">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/Banner6.png?raw=true" alt="dominio"/>
</div>
<br>
<br>


## 📱 Substantivos 📱
* JOBBER(Classe)
* SERVIÇO(Classe)
* CLIENTE(Classe)
* AGENDA(Classe)
* LOCAL(Atributo)
* DATA(Atributo)
* AVALIAÇÃO(Atributo)
* Chamado(Classe)

<br>

<br>

## 📷 Imagem do Diagrama de Classes! 📷  
<br>

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/ae67316c586d795b71295523013aa65a6f500298/images/Classes_Jobber.png?raw=true" alt="uc002"/>
</div>

<br>

| CLASSE | Prestador |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | - *Nome do Prestador*:   **nomePrestador**: Tipo String|
|  | - *CPF do prestador*:   **cpfPrestador** - Integer|
|  | - *Região*:  **regiao** - String |
|  |  |
| Métodos | + **CadastraPrestador**: Responsável por criar uma nova instância de Prestador |
|  | + **ConsultaPrestador**: Responsável por consultar um prestador específico |
|  | + **AlteraDados**: Altera dados do prestador como sua região |
|  |  |
| Associação| Agenda e Serviço |

<br>

<br>

| CLASSE | Cliente |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do Cliente|
| Atributos | - *Nome do Cliente*:   **nomeCliente**: Tipo String|
|  | - *CPF do cliente*:   **cpfCliente** - Integer|
|  | - *Região*:  **regiao** - String |
|  |  |
| Métodos |+ **CadastraCliente**: Responsável por criar uma nova instância de Cliente |
|  | + **ConsultaCliente**: Responsável por consultar um prestador específico |
|  | +**AlteraDados**: Altera dados do prestador como sua região |
|  |  |
| Associação| Contrato |

<br>

<br>

| CLASSE | Contrato |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador dos Contratos|
| Atributos | - *Contrato do Serviço*:   **contratoServico**: Tipo Servico|
|  | - *Local do Contrato*:   **contratoLocal** - String|
|  | - *Data do Contrato*:  **contratoData** - DateTime |
|  |  |
| Métodos | + **ConsultaContrato**: Responsável por trazer todas as informações do contrato |
|  |  |
| Associação| Pagamentos, Serviço, Chamado e Cliente |

<br>

<br>

| CLASSE | Tecnico |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | - *Registro do Técnico*:   **registroTecnico**: Tipo Integer|
|  | - *Nome do Técnico*:   **nomeTecnico** - String|
|  |  |
| Métodos | **Não Há** |
|  |  |
| Associação| Chamado |

<br>

<br>

| CLASSE | Agenda |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações da Agenda do Prestador|
| Atributos | - *Datas bloqueadas*:   **datasBloqueadas**: Tipo DateTime|
|  |  |
| Métodos | + **BloqueiaData**: Responsável por bloquear dias indisponíveis do Prestador |
|  | + **ConsultaAgenda**: Responsável por consultar os dias da Agenda|
|  |  |
| Associação| Prestador |

<br>

<br>

| CLASSE | Servico |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações dos Serviços|
| Atributos | - *Valor do Serviço*:   **valor**: Tipo float|
|  | - *Natureza do Serviço*:   **natureza* - String|
|  | - *Descrição do serviço*:  **descricao** - String |
|  |  |
| Métodos | + **CadastraServico**: Responsável por criar uma nova instância de Servico |
|  | + **ConsultaServico**: Responsável por consultar um servico específico |
|  | + **Contratar**: Realiza a contratação gerando um contrato |
|  |  |
| Associação| Prestador e Contrato |

<br>

<br>

| CLASSE | Pagamentos |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | - *Status do pagamento*:   **status**: Tipo String|
|  |  |
| Métodos | + **ConsultaStatusPagamento**: Responsável por consultar o status do pagamento (retorna o status) |
|  | + **RealizaPagamento**: Responsável por realizar um pagamento do Serviço|
|  |  |
| Associação| Contrato |


<br>

<br>

| CLASSE | Chamado |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações dos Chamados internos|
| Atributos | - *Assunto do chamado*:   **assunto**: Tipo String|
|  | - *Status do chamado*:   **status** - String|
|  | - *Resolução do chamado*:  **resolucao** - String |
|  |  |
| Métodos |+ **AbreChamado**: Responsável por mudar o Status do chamado para aberto, possibilitando interação do técnico |
|  | + **ConsultaChamado**: Responsável por consultar informações do chamado (retorna o id do chamado)|
|  | + **FechaChamado**: Responsável por mudar o Status do chamado para fechado |
|  | + **AnalisaChamado**: Responsável por enviar uma resposta sobre o chamado |
|  |  |
| Associação| Contrato e Tecnico |

<br>

## 📷 Imagem do Diagrama de Objetos! 📷  
<br>

No caso, contamos a história de uso de um contratante que não efetuou o pagamento do serviço, e com isso a prestadora abriu um chamado e o status do pagamento se mantém em "Aguardando".

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/Objetos_Jobber.drawio.png?raw=true" alt="uc002"/>
</div>