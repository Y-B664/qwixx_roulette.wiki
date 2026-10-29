# Diagrama de clases
Así es como se ve el diagrama del proyecto. Hay partes del diseño que son de forma inicial, y cuando se vayan a desarrollar las fases que siguen, se verificará si el diseño planteado es adecuado.
Se utilizó Mermaid para crear el diagrama UML. Donde este permite navegar por el diagrama con los controles que se ubican en la parte inferior derecha.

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
        class FacilBot
        class MedioBot
        class DificilBot
        class Apostador 
        class Comodinero 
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

    namespace gui {
        class VentanaPrincipal
        class VentanaJuego
        class VentanaResultados
    }

    namespace impOperacionesBD {
        class GestionConexiones
        class ImpOperacionesRegistro
    }

    namespace operacionesBD {
        class GenericDAO
    }

    class Jugador {
        -nombreUsuario: String
        -saldoPuntos: int
        -enDeuda: boolean
        -mazoPowerUps: Stack
        -fallosAcumulados: int
        -carton: Carton
    }

    class Stack {
        -powerUps: List~PowerUp~
    }

    class Bot

    class FacilBot

    class MedioBot

    class DificilBot

    class Apostador {
        <<interface>>
    +decidirApuesta():Apuesta
    }

    class Comodinero {
        <<interface>>
    +decidirUsoPowerUps():powerUp
    }

    class Carton {
        -filas: List~FilaColor~
        -casillasFallos: int
    }

    class FilaColor {
        -color: Color
        -tipoOrden: String
        -estaBloqueadaGlobal: boolean
        -candadoTachado: boolean
        -casillas: List~int~
    }

    class CasillaRuleta {
        -valor: int
        -color: Color
    }

    class Ruleta {
        -casillas: List~CasillaRuleta~
        -resultadoActual: CasillaRuleta
    }

    class Apuesta {
        -tipo: String
        -monto: int
        -prediccion: String
    }

    class PowerUp {
        -nombre: String
        -estadoUso: String
        -costo: int
        +aplicarEfecto(carton: Carton): void
    }

    class Partida {
        -estado: String
        -filasCompletadasTotales: int
        -apuestaInicialRealizada: boolean
        -bot: Bot
        -jugador: Jugador
        -turnoActual: Jugador
        -tiempoPorTurnoSegundos: int
    }

    class Ranking {
        -registros: List~Registro~
    }

    class Registro {
        -puesto: int
        -nombre: String
        -puntuacion: int
        -tipoPosicion: TipoPosicion
    }

    class GestorRanking {
        +validarUsuarioUnico(nombre: String): boolean
        +ordenarDescendente(registros: List~Registro~): List~Registro~
    }

    class Tienda {
        -cartasDisponibles: Stack
        -catalogoGlobal: Stack
    }

    class GenericDAO~T~ {
        <<interface>>
        +crear(objeto: T): void
        +obtenerTodos(): List~T~
        +actualizar(objeto: T): void
        +eliminar(objeto: T): void
    }

    class GestionConexiones {
        +obtenerConexion(): Connection
        +inicializarBD(): void
    }

    class ImpOperacionesRegistro {
    }

    class GestorPartida {
        +iniciarPartida(): Partida
        +otorgarComodinInicial(jugador:Jugador): void
        +controlarTemporizador(): void
        +finalizarPartida(partida: partida): void
        +configurarBot(nivelDificultad:String): Bot
        +calcularPuntajeFinal(jugador: Jugador): int
        +evaluarCondicionFin(): void
        +mostrarGanador(): Jugador
    }

    class GestorRuleta {
        +construirRuleta(): Ruleta
        +girarRuleta(): CasillaRuleta
        +aplicarReglaCeroVerde(): void
    }

    class GestorApuesta {
        +hacerApuesta(apuesta: Apuesta): boolean
        +solicitarApuestaInicial(): Apuesta
        +validarApuesta(apuesta: Apuesta): boolean
        +calcularPagoDinamico(): int
        +actualizarSaldo(jugador: Jugador): int
    }

    class GestorJugador {
        +crearJugador(): Jugador
        +confirmarGiro(): void
    }

    class GestorCarton {
        +validarCierreCandado(filaColor: FilaColor): boolean
        +bloquearIzquierda(valor: int): void
        +validarMarcacion(jugador: Jugador): boolean
        +sumarPuntosTotales(jugador: Jugador): int
        +marcarFallo(jugador: Jugador): boolean
        +generarFilas(jugador: Jugador): boolean
    }

    class GestorTienda {
        +generarOfertaAleatoria(): List~PowerUp~
        +comprarPowerUp(): PowerUp
        +abrirTienda(): Tienda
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

    class VentanaPrincipal {
        +mostrarMenu(): void
        +capturarDatos(): void
    }

    class VentanaJuego {
        +actualizarTablero(): void
        +mostrarTemporizador(): void
    }

    class VentanaResultados {
        +mostrarRanking(): void
    }

    %% Relaciones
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
    Partida "1" *-- "1" Jugador : tiene
    Partida "1" *-- "1" Bot : tiene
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
    Jugador <|-- Bot
    Bot <|-- FacilBot
    Bot <|-- MedioBot
    Bot <|-- DificilBot

    Apostador <|.. MedioBot
    Comodinero <|.. MedioBot

    Apostador <|.. DificilBot
    Comodinero <|.. DificilBot
    GestorPartida <.. VentanaPrincipal : usa
    GestorPartida <.. VentanaJuego : usa
    GestorPartida <.. VentanaResultados : usa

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
    GestorRanking ..> GenericDAO : administra