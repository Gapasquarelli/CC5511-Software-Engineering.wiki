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

|_**Cliente**_|
|---|
|1 - Cliente digita dados como localização, datas de preferência, quantidade e e espécie do pet e tipo de serviço necessário.|
|2 - Cliente cadastra seu pet no sistema, inserindo informações de vacinação, nome, idade e outras especificações do animal e confirma.|
|3 - São apresentados na tela os PetSitters que podem atender próximo à região e com datas congruentes às selecionadas pelo cliente.|
|4 - Cliente escolhe método de pagamento e digita dados de cartão se necessário.|
|5 - Cliente aguarda confirmação do PetSitter. |
|6 - Cliente aguarda retirada do pet. Caso o PetSitter cancele, o cliente é notificado. Do contrário, o cliente confirma a entrega do pet.|
|7 - Após cuidados, cliente aguarda a devolução do pet.|Cuida e devolve pet.|
|8 - Cliente confirma recebimento do pet.|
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

||Acompanhar Serviço|
|------|---------------|
|Atores:| Primário: PetSitter <br/> Secundário: Pet+|
|Sumário:| PetSitter acompanha e administra seus serviços |
|Pré-Condição:| PetSitter ter cadastrado suas datas disponíveis com sucesso. <br/> Além disso o o PetSitter precisa receber uma solicitação de serviço e confirma-la |
|Pós-Condição:| Pet Sitter deve confirmar o recebimento do pet. <br/> Após o o término do serviço, quando o pet for retirado pelo dono, deve confirmar o encerramento do trabalho.|
<br/>

|Fluxo Principal|
|:-------:|

|_**PetSitter**_|
|---|
|1 - PetSitter cadastra datas disponíveis, assim como restrições, para se tornar elegível para receber serviços. |
|2 - PetSitter recebe serviço e deve confirmar dentro de uma janela de tempo. |
|3 - Após a confirmação do pedido na data agendada o cliente leva o pet até o PetSitter, que por sua vez confirma o recebimento. |
|4 - Serviço é executado dentro das orientações fornecidas e é possível que o PetSitter acompanhe o progresso pelo aplicativo. |
|5 - Após o término do serviço o PetSitter deve esperar o dono retirar o pet. |
|6 - Assim que o pet é retirado pelo dono o PetSitter deve confirmar pelo aplicativo que a retirada foi feita. |
|7 - Após a confirmação do PetSitter em conjunto com a confirmação do dono do pet o serviço é considerado concluído. |
|8 - Quando o serviço é concluído o pagamento é liberado para o PetSitter dentro de alguns dias. |
<br/>


|Fluxo Alternativo|
|:-------:|

|_**PetSitter**_|_**Pet+**_|
|:---:|:---------------:|
|1 - No momento da confirmação o PetSitter cancela o serviço. | Recebe o cancelamento e notifica o cliente. |
|2 - PetSitter não confirma o serviço dentro da janela estipulada | Realiza o cancelamento automático do serviço e notifica o cliente. |<br/>
<br/>
<br/>