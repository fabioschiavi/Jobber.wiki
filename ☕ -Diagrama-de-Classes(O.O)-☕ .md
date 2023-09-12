## Conceito do  Negócio
<div style="allign:center; height:20%">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/Banner6.png?raw=true" alt="dominio"/>
</div>
<br>
<br>

## 📱 Substantivos 📱 

<br>

### Um modelo de domínio é amplamente utilizado para projetar objetos de software e será um dado de entrada requerido por vários artefatos subsequentes. O modelo de domínio ilustra as classes conceituais significativas em um domínio de problema; é o artefato mais importante a ser criado durante a análise.

<br>

<br>


## 🎰 Estratégia para identificar classes conceituais🎰 

<br>

### Uma técnica útil por sua simplicidade, é a análise linguística: identificar os substantivos e as frases que podem estar no lugar de um substantivo, nas descrições textuais de um domínio de problema, e considerá-los como candidatos a classes conceituais ou atributos.
### Esses são os substantivos escolhidos para a realização do diagrama abaixo


<br>

### SUBSTANTIVOS :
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

### Aqui está algumas imagens de exemplificação de nossos diagramas realizados na tabela anterior.

## 📷 Imagens Ilustrativas 📷  
<br>

<br>

<br>


##   🤯    Feito por Guilherme Reis  🤯  
<br>

### Diagrama referente a UC001 - Contrata Serviço
<br>

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/ModeloDominio/dominioDiagramaPedidoCliente.jpeg?raw=true" alt="logo"/>
</div>

<br>

<br>

##    🤠     Feito por Luiz Henrique   🤠   
<br>

### Diagrama referente a UC003 - Confirma Contratação
<br>
<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/ModeloDominio/modeloDominioJobber.drawio.png?raw=true" alt="logo"/>
</div>

<br>

<br>

##   🏓    Feito por Fabio Schiavi  🏓  
<br>

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/Jobber/blob/main/images/ModeloDominio/UCCO2modeloD.png?raw=true" alt="uc002"/>
</div>


<br>

| CLASSE | Prestador |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | + *Nome do Prestador*:   **nomePrestador**: Tipo String|
|  | # *CPF do prestador*:   **cpfPrestador** - Integer|
|  | + *Região*:  **regiao** - String |
|  |  |
| Métodos | + **CadastraPrestador**: Responsável por criar uma nova instância de Prestador |
|  | + **ConsultaPrestador**: Responsável por consultar um prestador específico |
|  | - **AlteraDados**: Altera dados do prestador como sua região |
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Cliente |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do Cliente|
| Atributos | + *Nome do Cliente*:   **nomeCliente**: Tipo String|
|  | # *CPF do cliente*:   **cpfCliente** - Integer|
|  | + *Região*:  **regiao** - String |
|  |  |
| Métodos |+ **CadastraCliente**: Responsável por criar uma nova instância de Cliente |
|  | + **ConsultaCliente**: Responsável por consultar um prestador específico |
|  | -**AlteraDados**: Altera dados do prestador como sua região |
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Contrato |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador dos Contratos|
| Atributos | - *Contrato do Serviço*:   **contratoServico**: Tipo Servico|
|  | + *Local do Contrato*:   **contratoServico** - String|
|  | + *Data do Contrato*:  **contratoData** - DateTime |
|  |  |
| Métodos | + **ConsultaContrato**: Responsável por trazer todas as informações do contrato |
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Tecnico |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | - *Registro do Técnico*:   **registroTecnico**: Tipo Integer|
|  | + *Nome do Técnico*:   **nomeTecnico** - String|
|  |  |
| Métodos | **Não Há** |
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Agenda |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações da Agenda do Prestador|
| Atributos | - *Datas bloqueadas*:   **datasBloqueadas**: Tipo DateTime|
|  |  |
| Métodos | - **BloqueiaData**: Responsável por bloquear dias indisponíveis do Prestador |
|  | + **ConsultaAgenda**: Responsável por consultar os dias da Agenda|
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Servico |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações dos Serviços|
| Atributos | + *Valor do Serviço*:   **valor**: Tipo float|
|  | + *Natureza do Serviço*:   **natureza* - String|
|  | + *Descrição do serviço*:  **descricao** - String |
|  |  |
| Métodos | - **CadastraServico**: Responsável por criar uma nova instância de Servico |
|  | + **ConsultaServico**: Responsável por consultar um servico específico |
|  | + **Contratar**: ARealiza a contratação gerando um contrato |
|  |  |
| Associação| Não Há |

<br>

<br>

| CLASSE | Pagamentos |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações do prestador de Serviços|
| Atributos | + *Status do pagamento*:   **status**: Tipo String|
|  |  |
| Métodos | + **ConsultaStatusPagamento**: Responsável por consultar o status do pagamento (retorna o status) |
|  | - **RealizaPagamento**: Responsável por realizar um pagamento do Serviço|
|  |  |
| Associação| Não Há |


<br>

<br>

| CLASSE | Chamado |
| ------------- | ------------- |
| Descrição| Classe  que armazena informações dos Chamados internos|
| Atributos | + *Assunto do chamado*:   **assunto**: Tipo String|
|  | + *Status do chamado*:   **status** - String|
|  | + *Resolução do chamado*:  **resolucao** - String |
|  |  |
| Métodos |+ **AbreChamado**: Responsável por mudar o Status do chamado para aberto, possibilitando interação do técnico |
|  | + **ConsultaChamado**: Responsável por consultar informações do chamado (retorna o id do chamado)|
|  | - **FechaChamado**: Responsável por mudar o Status do chamado para fechado |
|  | + **AnalisaChamado**: Responsável por enviar uma resposta sobre o chamado |
|  |  |
| Associação| Não Há |

<br>

