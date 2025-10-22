
# Atores
* Espectadores
* Participantes
* Gerentes
* Organizadores
* Desenvolvedores


# Use Cases
1. Inscrição nos torneios
2. Comprar um produto
3. Criar um torneio
4. Consultar os resultados de um torneio
5. Editar os resultados de um torneio


# Ações comuns
* Entrar no sistema
* Aceder à página dos torneios


# Use Case 1 
Nome: Inscrição nos torneios <br>
Atores: Participante <br>
Comportamento normal: <br>
1. O participante entra no sistema;<br>
2. O participante dirige-se até à página dos torneios;<br>
3. O participante seleciona o torneio desejado;<br>
4. O participante solicita inscrição no torneio;<br>
4. O sistema confirma que o participante se pode inscrever no torneio;<br>
5. O sistema avisa o participante que está inscrito no torneio;<br>

Extensões:<br>
4. O sistema confirma que o participante se pode inscrever no torneio<br>
* 4.a.1 O sistema deteta que o torneio já chegou ao limite de inscrições;
* 4.a.2 O sistema avisa o participante e volta ao passo 2.


# Use Case 2
Nome: Comprar um produto <br>
Atores: Participante, Espectador <br>
Comportamento normal: <br>
1. O cliente entra no sistema;<br>
2. O cliente dirige-se até à página dos produtos;<br>
3. O cliente pede ao sistema para adicionar o produto desejado ao carrinho;<br>
4. O sistema confirma que o produto está em stock;<br>
5. O sistema adiciona o produto ao carrinho do cliente;<br>
6. O cliente confirma a compra;<br>
7. O sistema pede os dados de pagamento ao cliente;<br>
8. O cliente insere os dados de pagamento;<br>
9. O sistema confirma os dados de pagamento;<br>
10. O sistema avisa que o pagamento foi feito e o número da compra;<br>

Extensões:<br>
4. O sistema confirma que o produto está em stock<br>
* 4.a.1 O sistema deteta que o produto não está em stock;<br>
* 4.a.2 O sistema avisa o cliente e volta ao passo 2;<br>
9. O sistema confirma os dados de pagamento;<br>
* 9.a.1 O sistema deteta que os dados de pagamento estão incorretos;<br>
* 9.a.2 O sistema avisa o cliente e volta ao passo 7.


# Use Case 3
Nome: Criar um torneio <br>
Atores: Organizador <br>
Comportamento normal: <br>
1. O organizador entra no sistema;<br>
2. O organizador dirige-se até à página dos torneios;<br>
3. O organizador seleciona o botão de criar um torneio;<br>
4. O organizador insere os dados do torneio;<br>
5. O sistema valida os dados do torneio;<br>
6. O sistema avisa o Organizador que o torneio foi criado;<br>

Extensões:<br>