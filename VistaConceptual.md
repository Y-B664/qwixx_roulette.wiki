# Diagrama de clases
Así es como se ve el diagrama del proyecto. Hay partes del diseño que son de forma inicial, y cuando se vayan a desarrollar las fases que siguen, se verificará si el diseño planteado es adecuado.
Se utilizó Mermaid para crear el diagrama UML. Donde este permite navegar por el diagrama con los controles que se ubican en la parte inferior derecha.

```mermaid
classDiagram
    namespace controllers {
        class VentanaPrincipalController {
            -jugadorEnSesion: String
            +getJugadorEnSesion() String
        }
        class VentanaDificultadController {
            -nombreJugador: String
            -dificultadSeleccionada: String
            +setNombreJugador(nombreJugador: String) void
        }
        class VentanaJuegoController {
            -jugador: Jugador
            -botRival: Bot
            +configurarPartida(nombreJugador: String, dificultadBot: Dificultad) void
            +iniciarPartida() boolean
            +actualizarSaldoJugador() void
        }
        class VentanaResultadosController {
            -ventanaPrincipalController: VentanaPrincipalController
            -impOperacionesRegistro: ImpOperacionesRegistro
            -nombreJugadorActual: String
            -puntosJugadorActual: Integer
            +configurarContexto(principal: VentanaPrincipalController, nombre: String, puntos: Integer) void
            +cargarRanking() void
        }
    }

    namespace datos {
        class Jugador {
            -nombreUsuario: String
            -saldoPuntos: int
            -enDeuda: int
            -mazoPowerUps: java.util.Stack
            -carton: Carton
            -giroConfirmado: boolean
        }
        class Partida {
            -estado: EstadoPartida
            -filasCompletadasTotales: int
            -apuestaInicialRealizada: boolean
            -jugadores: Jugador[]
            -turnoActual: Jugador
            -ganador: Jugador
            -tiempoPorTurnoSegundos: int
            -giroConfirmado: boolean
        }
        class Apuesta {
            -tipo: TipoApuesta
            -monto: int
            -prediccion: String
        }
        class PowerUp {
            -nombre: String
            -descripcion: String
            -estadoUso: String
            -costo: int
            +aplicarEfecto(objetivo: Object) void
            +clonarDisponible() PowerUp
        }
        class Ruleta {
            -casillas: List~CasillaRuleta~
            -resultadoActual: CasillaRuleta
        }
        class CasillaRuleta {
            -valor: int
            -color: Color
        }
        class Tienda {
            -cartasDisponibles: Stack
            -catalogoGlobal: Stack
        }
        class Stack {
            -powerUps: List~PowerUp~
        }
        class Ranking {
            -registros: List~Registro~
        }
        class Registro {
            -nombre: String
            -puntuacion: int
        }
        class TipoApuesta {
            <<enumeration>>
            COLOR
            NUMERO
            PAROIMPAR
        }
        class TipoPosicion {
            <<enumeration>>
            ORO
            PLATA
            BRONCE
            SIN_TIPO
        }
        class Color {
            <<enumeration>>
            ROJO
            AMARILLO
            VERDE
            AZUL
            NEGRO
        }
        class Dificultad {
            <<enumeration>>
            FACIL
            MEDIO
            DIFICIL
        }
        class EstadoPartida {
            <<enumeration>>
            EN_CURSO
            FINALIZADA
            CANCELADA
        }
    }

    namespace datos.carton {
        class Carton {
            -filas: List~FilaColor~
            -casillasFallos: int
            -fallos: int
        }
        class FilaColor {
            -color: Color
            -estaBloqueadaGlobal: boolean
            -candadoTachado: boolean
            -casillas: CasillaCarton[]
        }
        class CasillaCarton {
            -valor: int
            -marcada: boolean
            -bloqueada: boolean
        }
    }

    namespace datos.bot {
        class Bot {
            +ejecutarTurno(resultadoRuleta: CasillaRuleta, gestorCarton: GestorCarton, comodinCeroActivo: boolean) boolean
        }
        class FacilBot {
            #elegirCasilla(candidatos: List~CasillaCarton~, fila: FilaColor) CasillaCarton
        }
        class MedioBot {
            +decidirApuesta() Apuesta
            +decidirUsoPowerUps() PowerUp
        }
        class DificilBot {
            +decidirApuesta() Apuesta
            +decidirUsoPowerUps() PowerUp
        }
        class Apostador {
            <<interface>>
            +decidirApuesta() Apuesta
        }
        class Comodinero {
            <<interface>>
            +decidirUsoPowerUps() PowerUp
        }
    }

    namespace gestion {
        class GestorPartida {
            -gestorJugador: GestorJugador
            -gestorCarton: GestorCarton
            -gestorTemporizador: GestorTemporizador
            -partida: Partida
            +iniciarPartida(numeroJugadores: int, jugador: Jugador) Partida
            +controlarTemporizador(segundos: int, iniciar: boolean, accion: Runnable) void
            +finalizarPartida() void
            +cancelarPartida() void
            +evaluarCondicionFin() boolean
            +configurarBot(nivelDificultad: Dificultad) Bot
            +agregarBot(bot: Bot) boolean
            +calcularPuntajeFinal() void
            +mostrarGanador() Jugador
        }
        class GestorJugador {
            -impOperacionesRegistro: GenericDAO
            +crearJugador(nombreUsuario: String, mazoPowerUps: java.util.Stack, carton: Carton) Jugador
            +confirmarGiro(jugador: Jugador) boolean
        }
        class GestorRuleta {
            -ruleta: Ruleta
            -comodinCeroActivo: boolean
            +construirRuleta() Ruleta
            +girarRuleta() CasillaRuleta
            +aplicarReglaCeroVerde() void
            +isComodinCeroActivo() boolean
        }
        class GestorApuesta {
            -apuestaActual: Apuesta
            +hacerApuesta(apuesta: Apuesta) boolean
            +solicitarApuestaInicial() Apuesta
            +validarApuesta(apuesta: Apuesta) boolean
            +calcularPagoDinamico() int
            +actualizarSaldo(jugador: Jugador) int
        }
        class GestorCarton {
            +generarFilas() List~FilaColor~
            +crearCarton(casillasFallos: int) Carton
            +validarMarcacion(fila: FilaColor, casilla: CasillaCarton, resultado: CasillaRuleta) boolean
            +marcarFallo(jugador: Jugador) boolean
            +bloquearIzquierda(valor: int, fila: FilaColor) boolean
            +validarCierreCandado(fila: FilaColor) boolean
            +sumarPuntosTotales(jugador: Jugador) int
        }
        class GestorStack {
            +agregarPowerUp(mazo: java.util.Stack, powerUp: PowerUp) void
            +obtenerDisponibles(mazo: java.util.Stack) List~PowerUp~
            +usarPowerUp(mazo: java.util.Stack, seleccionado: PowerUp) boolean
            +reorganizar(stack: List~PowerUp~) List~PowerUp~
        }
        class GestorTemporizador {
            -timer: Timer
            +iniciar(segundos: int, accionAlFinalizar: Runnable) void
            +detener() void
        }
        class GestorTienda {
            -tienda: Tienda
            +generarOfertaAleatoria() List~PowerUp~
            +comprarPowerUp() PowerUp
            +comprarPowerUp(seleccionado: PowerUp, comprador: Jugador) boolean
            +abrirTienda() Tienda
        }
        class GestorRanking {
            +validarUsuarioUnico(nombre: String) boolean
            +ordenarDescendente(registros: List~Registro~) List~Registro~
        }
    }

    namespace gui {
        class Launcher
        class IndicadorTurnoUI {
            -contenedor: HBox
            -indicadorEstado: Circle
            -lblQuienJuega: Label
            -lblParticipantes: Label
            +setTurno(esTurnoJugador: boolean, nombreJugador: String, nombreBot: String) void
        }
    }

    namespace operacionesBD {
        class GenericDAO~T~ {
            <<interface>>
            +crear(objeto: T) int
            +obtenerTodos() List~T~
            +actualizar(objeto: T) int
            +eliminar(objeto: T) boolean
            +existePorNombre(nombre: String) boolean
        }
    }

    namespace impOperacionesBD {
        class GestionConexiones {
            -propiedades: Properties
            -user: String
            -password: String
            -url: String
            +obtenerConexion() Connection
            +inicializarBD() void
        }
        class ImpOperacionesRegistro {
            -connection: Connection
            -gestionConexiones: GestionConexiones
            +crear(objeto: Registro) int
            +obtenerTodos() List~Registro~
            +actualizar(objeto: Registro) int
            +eliminar(objeto: Registro) boolean
            +existePorNombre(nombre: String) boolean
        }
    }

    Jugador "1" *-- "1" Carton : tiene
    Carton "1" *-- "4" FilaColor : contiene
    FilaColor "1" *-- "13" CasillaCarton : contiene
    FilaColor --> Color : usa
    CasillaRuleta --> Color : usa
    Ruleta "1" *-- "37" CasillaRuleta : contiene
    Jugador --> PowerUp : tiene en java.util.Stack
    Tienda "1" *-- "2" Stack : mantiene catalogo y oferta
    Stack "1" o-- "0..*" PowerUp : almacena
    Jugador --> Apuesta : realiza
    Apuesta --> TipoApuesta : tipo
    Partida "1" o-- "1..*" Jugador : jugadores
    Partida --> Jugador : turnoActual y ganador
    Partida --> EstadoPartida : estado
    Ranking "1" o-- "0..*" Registro : contiene

    Bot --|> Jugador
    FacilBot --|> Bot
    MedioBot --|> Bot
    DificilBot --|> Bot
    MedioBot ..|> Apostador
    MedioBot ..|> Comodinero
    DificilBot ..|> Apostador
    DificilBot ..|> Comodinero

    GestorPartida ..> GestorJugador : coordina
    GestorPartida ..> GestorCarton : coordina
    GestorPartida ..> GestorTemporizador : controla
    GestorPartida --> Partida : administra
    GestorPartida ..> Dificultad : configura
    GestorPartida ..> Bot : crea
    GestorJugador ..> GenericDAO : consulta
    GestorJugador ..> Jugador : crea
    GestorCarton ..> Carton : crea y gestiona
    GestorCarton ..> CasillaCarton : valida y modifica
    GestorCarton ..> CasillaRuleta : compara
    GestorRuleta --> Ruleta : construye y gira
    GestorRuleta ..> CasillaRuleta : selecciona
    GestorApuesta ..> Apuesta : valida y calcula
    GestorApuesta ..> Jugador : consulta saldo
    GestorStack ..> PowerUp : gestiona
    GestorTienda --> Tienda : administra
    GestorTienda ..> Jugador : cobra compra
    GestorTienda ..> PowerUp : ofrece
    GestorRanking ..> Registro : ordena

    ImpOperacionesRegistro ..|> GenericDAO
    ImpOperacionesRegistro --> GestionConexiones : obtiene conexión
    ImpOperacionesRegistro ..> Registro : persiste

    VentanaPrincipalController ..> VentanaDificultadController : navega
    VentanaPrincipalController ..> VentanaResultadosController : abre ranking
    VentanaDificultadController ..> VentanaJuegoController : inicia partida
    VentanaJuegoController ..> GestorPartida : coordina partida
    VentanaJuegoController ..> GestorRuleta : controla ruleta
    VentanaJuegoController ..> GestorApuesta : gestiona apuestas
    VentanaJuegoController ..> GestorTienda : gestiona tienda
    VentanaJuegoController ..> GestorStack : gestiona power-ups
    VentanaJuegoController ..> GestorCarton : gestiona carton
    VentanaJuegoController ..> GestorJugador : gestiona jugador
    VentanaJuegoController ..> VentanaResultadosController : muestra resultados
    VentanaJuegoController ..> IndicadorTurnoUI : actualiza turno
    VentanaResultadosController ..> ImpOperacionesRegistro : consulta ranking
    VentanaResultadosController ..> VentanaPrincipalController : vuelve al menu
    Launcher ..> VentanaPrincipalController : carga pantalla inicial
