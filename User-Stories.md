# Cenário 1

## Estado Inicial

>* Um utilizador pretende participar nos torneios do evento.

## Comportamento Normal

>* O utilizador inscreve-se no sistema como participante.
>* O utilizador acede à página dos torneios, escolhe o torneio no qual pretende participar e é-lhe mostrado uma opção para se inscrever no torneio. Após carregar no botão para se inscrever, é gerada uma caixa de confirmação para o utilizador escolher se quer realmente inscrever-se no torneio ou cancelar a inscrição.
>* Após a inscrição ser feita é gerada uma caixa de informação na página para o informar que foi inscrito no torneio com sucesso.

## O Que Pode Correr Mal

>* O nome de utilizador que escolheu para se registar já está em uso. É mostrada uma mensagem para o informar que o registo não foi concluido e que deverá utilizar um outro nome de utilizador.
>* Não existem vagas disponiveis no torneio. É gerada uma caixa de informação na página para o informar que não foi possivel inscrever-se no torneio pois o mesmo atingiu o limite de inscrições.

## Estado Final

>* O utilizador continua registado no sistema, na página dos torneios e está inscrito no torneio.

<br>

# Cenário 2

## Estado Inicial

>* Um utilizador pretende participar no evento como espectador e comprar algo.

## Comportamento Normal

>* O utilizador inscreve-se no sistema como espectador.
>* Vai até à página dos produtos e seleciona o produto que deseja comprar. Após carregar no botão para comprar o produto é-lhe mostrado uma página para fazer o pagamento. Nessa página ele escolhe como pretende pagar, coloca os dados de pagamento e confirma o pagamento.
>* Após o pagamento ser feito é gerada uma caixa de informação para o informar que o pagamento foi bem sucedido e pode fazer o levantamento da compra na loja.

## O Que Pode Correr Mal

>* O nome de utilizador que escolheu para se registar já está em uso. É mostrada uma mensagem para o informar que o registo não foi concluido e que deverá utilizar um outro nome de utilizador.
>* O produto que o utilizador pretende comprar já não está disponivel. É mostrada uma mensagem para o informar que o produto já não está disponivel.
>* Os dados de pagamento estão incorretos. É mostrada uma mensagem a informar que os dados de pagamento estão incorretos.

## Estado Final

>* O utilizador continua registado no sistema, na página dos produtos.

<br>

# Cenário 3

## Estado Inicial

>* Um utilizador priviligiado pretende criar um torneio.

## Comportamento Normal

>* O utilizador entra no sistema utilizando as suas credenciais.
>* Entra na página dos torneios e carrega no botão para criar um novo torneio. Após isso é direcionado para uma página à parte onde introduz os dados do torneio.
>* O utilizador introduz os dados e carrega no botão para criar o torneio.
>* Após o torneio ser criado, aparece na página dos torneios e pode ser visto por todos os utilizadores.

## O Que Pode Correr Mal

>* As credenciais estão erradas. É mostrada uma mensagem para o utilizador introduzir as credenciais corretas.
>* Os dados que introduziu estão em conflito com os dados de um torneio criado préviamente. Têm o mesmo nome, decorrem ao mesmo tempo. É mostrada uma mensagem ao utilizador que o informa quais os dados que estão em conflito.

## Estado Final

>* O utilizador continua registado no sistema na página dos torneios.
<br>

