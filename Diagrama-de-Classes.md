# Classes
* Utilizador <br>
* Inscrição no evento <br>
* Inscrição no torneio <br>
* Pagamento <br>
* Torneio <br>
* ResultadoTorneio <br>
* Partida <br>
* ResultadoPartida <br>


# Atributos

## Utilizador
> \+ id: Integer [1] {readOnly} <br>
> \+ nome: String [1] <br>
> \+ estudante: Boolean [1] <br>
> \+ previlegiado: Boolean [1] <br>


## Inscrição no evento
> \+ id: Integer [1] {readOnly} <br>
> \+ estado: String [1] <br>

## Inscrição no torneio
> \+ id: Integer [1] {readOnly} <br>
> \+ data: Date [1] {readOnly} <br>
> \+ estado: String [1] <br>


## Pagamento
> \+ id: Integer [1] {readOnly} <br>
> \+ valor: Double [1] {readOnly} <br>
> \+ data: DateTime [1] {readOnly} <br>
> \+ metodo: String [1] {readOnly} <br>
> \+ estado: String [1] <br>


## Torneio
> \+ id: Integer [1] {readOnly} <br>
> \+ nome: String [1] <br>
> \+ data: DateTime [1] <br>
> \+ participantes: Integer [1] <br>
> \+ resultado: String [1] <br>
> \+ estado: String [1] <br>


## ResultadoTorneio
> \+ id: Integer [1] {readOnly} <br>
> \+ vencedor: Utilizador [1] <br>


## Partida
> \+ id: Integer [1] {readOnly} <br>
> \+ data: DateTime [1] <br>
> \+ jogador1: Utilizador [1] {readOnly} <br>
> \+ jogador2: Utilizador [1] {readOnly} <br>
> \+ vencedor: Utilizador [1] {readOnly} <br>
> \+ estado: String [1] <br>


## ResultadoPartida
> \+ id: Integer [1] {readOnly} <br>
> \+ pontuacaoJogador1: Integer [1] <br>
> \+ pontuacaoJogador2: Integer [1] <br>
> \+ vencedor: Utilizador [1] {readOnly} <br>


# Operações

## Utilizador <br>
> \+ inscriçãoEvento () : InscricaoEvento <br>
> \+ cancelarInscriçãoEvento () : Boolean <br>
> \+ inscriçãoTorneio (torneio: Torneio) : InscricaoTorneio <br>
> \+ cancelarInscriçãoTorneio (torneio: Torneio) : Boolean <br> 
> \+ efetuarPagamento (valor: Double, metodo: String) : Pagamento <br>
> \+ consultarResultadosTorneio (torneio: Torneio) : List<ResultadoTorneio> <br>
> \+ consultarResultadosPartida (partida: Partida) : List<ResultadoPartida> <br>


## Inscrição no evento <br>
> \+ validarInscricao () : Boolean <br>


## Inscrição no torneio <br>
> \+ validarInscricao () : Boolean <br>


## Pagamento <br>
> \+ validarPagamento (): Boolean <br>


## Torneio <br>
> \+ validarInscrição () : Boolean <br>
> \+ criarTorneio (nome: String, data: Date) : Torneio <br>
> \+ editarTorneio (torneio: Torneio) : Boolean <br>
> \+ cancelarTorneio (torneio: Torneio) : Boolean <br>
> \+ adicionarResultado(partida: Partida, resultado: ResultadoPartida): Boolean <br>


## ResultadoTorneio <br>
> \+ atualizarResultado () : Boolean <br>


## Partida <br>
> \+ validarInscrição () : Boolean <br>
> \+ criarPartida (jogador1: Utilizador, jogador2: Utilizador, data: DateTime) : Torneio <br>
> \+ editarPartida (partida: Partida) : Boolean <br>
> \+ cancelarPartida (partida: Partida) : Boolean <br>
> \+ adicionarResultado(partida: Partida, resultado: ResultadoPartida): Boolean <br>


## ResultadoPartida <br>


