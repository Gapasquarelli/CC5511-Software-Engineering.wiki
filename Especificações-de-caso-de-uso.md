# Agendar Serviço (Cliente) - Gabriel Vieira
||Agendar Serviço|
|------|---------------|
|Atores:| Primário: Cliente <br/> Secundário: Pet+|
|Sumário:| Cliente realiza agendamento do Pet+|
|Pré-Condição:| Página de agendamento é exibida e cliente deve ter cadastrado o seu pet|
|Pós-Condição:| Agendamento é salvo e PetSitter e empresa são notificados. <br/> Cliente espera confirmação do PetSitter. <br/> Após confirmação, Cliente deve esperar retirada e, após, a devolução do Pet.|
<br/>

|Fluxo Principal|
|:-------:|

|_**Cliente**_|_**Pet+**_|
|:---:|:---------------:|
|1 - Cliente digita dados como localização, datas de preferência, quantidade e e espécie do pet e tipo de serviço necessário.|
|2 - Cliente cadastra seu pet no sistema, inserindo informações de vacinação, nome, idade e outras especificações do animal e confirma.| Apresenta na tela os PetSitters que podem atender próximo à região e com datas congruentes às selecionadas pelo cliente.|
|3 - Cliente escolhe método de pagamento e digita dados de cartão se necessário.|
|4 - Cliente aguarda confirmação do PetSitter. |
|5 - Cliente aguarda retirada do pet. Caso o PetSitter cancele, o cliente é notificado. Do contrário, o cliente confirma a entrega do pet.|
|6 - Após cuidados, cliente aguarda a devolução do pet.|Cuida e devolve pet.|
|7 - Cliente confirma recebimento do pet.|
<br/>


|Fluxo Alternativo|
|:-------:|

|_**Cliente**_|_**Pet+**_|
|:---:|:---------------:|
|1 - No método do pagamento, cliente decide cancelar ou não realiza pagamento. |Agendamento cancelado automaticamente.|
|2 - Decide cancelar na aba "Meus Agendamentos" |Agendamento é cancelado e PetSitter é notificado.|<br/>
<br/>
<br/>

# Acompanhar Serviço (Pet Sitter) - Gabriel Pasquarelli

||Acompanhar e Confirmar Serivço|
|------|---------------|
|Atores:| Primário: PetSitter <br/> Secundário: Pet+|
|Sumário:| PetSitter acompanha e administra seus serviços |
|Pré-Condição:| PetSitter deve solicitar no aplicativo para visualizar seus serviços <br/> Além disso o PetSitter precisa ter um serviço pendente em sua conta.|
|Pós-Condição:| PetPlus deve atualizar as informações e informar ao PetSitter. <br/> Além disso a PetPlus deve informar o cliente de que um cuidador aceitou o serviço e ele está confirmado.|
<br/>


|_**Fluxo Principal**_|
|---|
|1 - PetSitter seleciona a opção para ver seus trabalhos. |
|2 - PetPlus retorna a lista de todos os trabalhos que estão pendentes, confirmados e em andamento. |
|3 - PetSitter seleciona um serviço pendente de aprovação |
|4 - PetPlus retorna os detalhes do serviço com data e observações |
|5 - PetSitter confirma trabalho na data agendada |
|6 - PetPlus atualiza o status do serviço para confirmado e detalha para o PetSitter |
|7 - PetSitter solicita para ver detalhes do serviço confirmado |
|8 - PetPlus retorna informações de data e detalhes do serviço |
<br/>

|_**Fluxo Alternativo**_|
|---|
|5.1 - Ao receber os detalhes o PetSitter recusa o serviço.|
|5.1.2 - PetPlus recebe o cancelamento e altera o status do serviço para cancelado|
|5.1.3 - Após o serviço cancelado a PetPlus informa o cliente de que o serviço foi cancelado|
<br/>
<br/>
<br/>