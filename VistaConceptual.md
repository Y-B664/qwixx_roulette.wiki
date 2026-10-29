```mermaid
classDiagram

    namespace datos {
        class Jugador
        class Bot
        class Carton
        class FilaColor
        class Ruleta
        class CasillaRuleta
        class Apuesta
        class PowerUp
        class Stack
        class Partida
        class Tienda
        class Ranking
        class Registro
        class TipoPosicion
        class Color
    }

    namespace gestion {
        class GestorPartida
        class GestorJugador
        class GestorRuleta
        class GestorApuesta
        class GestorCarton
        class GestorTienda
        class GestorRanking
    }

    namespace gui{
        class VentanaPrincipal
        class VentanaJuego
        class VentanaResultados
    }

   namespace impOperacionesBD{

        class GestionConexiones
        class ImpOperacionesRegistro
    }

    namespace operacionesBD{
        
        class GenericDAO
    }

    class Jugador {
        -String nombreUsuario
        -int saldoPuntos
        -boolean enDeuda
        -Stack mazoPowerUps
        -int fallosAcumulados
        -Carton carton
    }

    class Stack {
        -List~PowerUp~ powerUps
    }

    class Bot {
        -String nivelDificultad
        +ejecutarTurnoBot()
    }

    class Carton {
        -List~FilaColor~ filas
        -int casillasFallos
    }

    class FilaColor {
        -Color color
        -String tipoOrden
        -boolean estaBloqueadaGlobal
        -boolean candadoTachado
    }

    class CasillaRuleta {
        -int valor
        -Color color
    }

    class Ruleta {
        -List~CasillaRuleta~ casillas
        -CasillaRuleta resultadoActual
    }

    class Apuesta {
        -String tipo
        -int monto
        -String prediccion
    }

    class PowerUp {
        -String nombre
        -String estadoUso
        -int costo
        +aplicarEfecto(carton Carton)
    }

    class Partida {
        -String estado
        -int filasCompletadasTotales
        -boolean apuestaInicialRealizada
    }

    class Ranking {
        -List~Registro~ registros
    }

    class Registro {
        -int puesto
        -String nombre
        -int puntuacion
        -TipoPosicion tipoPosicion
    }

    class GestorRanking {
        +validarUsuarioUnico(nombre String)
        +ordenarDescendente(registros List~Registro~)
    }

    class Tienda {
        -Stack cartasDisponibles
        -Stack catalogoGlobal
    }

    class GenericDAO{
        <<interface>>
        +crear()
        +obtenerTodos()
        +actualizar()
        +eliminar()
    }

    class GestionConexiones{
        +obtenerConexion()
        +inicializarBD()
    }
    class ImpOperacionesRegistro {

    }

    class GestorPartida {
        +iniciarPartida()
        +otorgarComodinInicial()
        +controlarTemporizador()
        +finalizarPartida()
        +configurarBot()
        +calcularPuntajeFinal(jugador Jugador)
        +evaluarCondicionFin()
    }

    class GestorRuleta {
        +construirRuleta()
        +girarRuleta()
        +aplicarReglaCeroVerde()
    }

    class GestorApuesta {
        +hacerApuesta(apuesta Apuesta)
        +solicitarApuestaInicial()
        +validarApuesta()
        +calcularPagoDinamico()
        +actualizarSaldo()
    }

    class GestorJugador {
        +crearJugador()
        +confirmarGiro()
    }

    class GestorCarton {
        +validarCierreCandado(FilaColor filaColor)
        +bloquearIzquierda(valor int)
        +validarMarcacion()
        +sumarPuntosTotales()
        +marcarFallo()
    }

    class GestorTienda {
        +generarOfertaAleatoria()
        +comprarPowerUp(powerUp PowerUp)
        +abrirTienda()
    }

    class TipoPosicion {
        <<enumeration>>
        ORO
        PLATA
        BRONCE
    }

    class Color {
        <<enumeration>>
        AMARILLO
        AZUL
        VERDE
        ROJO
        NEGRO
    }

    %% VISTAS (GUI)
    class VentanaPrincipal {
        +mostrarMenu()
        +capturarDatos()
    }
    class VentanaJuego {
        +actualizarTablero()
        +mostrarTemporizador()
    }
    class VentanaResultados {
        +mostrarGanador()
        +mostrarRanking()
    }

    Jugador <|-- Bot : hereda
    Jugador "1" *-- "1" Carton : tiene
    Carton "1" *-- "4" FilaColor : contiene
    FilaColor --> Color : utiliza
    Ruleta "1" *-- "37" CasillaRuleta : contiene
    CasillaRuleta --> Color : utiliza
    Jugador "1" *-- "1" Stack : posee
    Stack "1" o-- "0..*" PowerUp : almacena
    Jugador --> Apuesta : realiza
    Jugador --> PowerUp : compra
    Partida --> Jugador : administra
    Partida --> Ruleta : utiliza
    Partida --> Ranking : actualiza
    Ranking "1" *-- "0..*" Registro : contiene
    Registro --> TipoPosicion : utiliza
    Tienda "1" o-- "3" PowerUp : ofrece
    Tienda --> Stack : administra cartas
    
    GestorPartida ..> Partida : coordina
    GestorPartida ..> GestorJugador : coordina jugadores
    GestorPartida ..> GestorRuleta : controla giros
    GestorPartida ..> GestorApuesta : coordina apuestas
    GestorPartida ..> GestorCarton : consulta puntuaciones
    GestorPartida ..> GestorTienda : coordina tienda
    GestorPartida ..> GestorRanking : actualiza ranking
    GestorPartida ..> Bot : configura y controla
    GestorPartida ..> VentanaPrincipal : controla vista
    GestorPartida ..> VentanaJuego : controla vista
    GestorPartida ..> VentanaResultados : controla vista
    GestorRuleta ..> Ruleta : construye y gira
    GestorRuleta ..> CasillaRuleta : utiliza
    GestorApuesta ..> Apuesta : valida y calcula
    GestorApuesta ..> Jugador : actualiza saldo
    GestorApuesta ..> Ruleta : consulta resultado
    GestorJugador ..> Jugador : crea y coordina
    GestorJugador ..> GestorApuesta : solicita apuestas
    GestorJugador ..> GestorCarton : solicita validaciones
    GestorJugador ..> GestorTienda : solicita compras
    GestorJugador ..> GestorRuleta : confirma giro
    GestorTienda ..> Tienda : administra compras
    GestorTienda ..> Jugador : cobra compra
    GestorTienda ..> PowerUp : entrega potenciador
    GestorRanking ..> Ranking : administra
    GestorRanking ..> Registro : ordena y valida
    GestorCarton ..> Carton : gestiona
    GestorCarton ..> Jugador : registra fallos
    GenericDAO <|.. ImpOperacionesRegistro
    GestorRanking ..>  ImpOperacionesRegistro: administra



