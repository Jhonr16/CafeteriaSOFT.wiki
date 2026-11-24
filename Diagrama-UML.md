```mermaid
classDiagram
    direction TB

    namespace modelo {
        class TipoItem {
            <<enumeration>>
            BEBIDA
            PLATO
            ACOMPANAMIENTO
            POSTRE
            ADICION
        }

        class EstadoPedido {
            <<enumeration>>
            CREADO
            EN_PREPARACION
            LISTO
        }

        class MedioPago {
            <<enumeration>>
            EFECTIVO
            TARJETA
            TRANSFERENCIA
        }

        class ItemMenu {
            <<abstract>>
            -String codigo
            -String nombre
            -double precioBase
            -TipoItem tipo
            -boolean disponible
            +getDescripcionDetallada()* String
            +calcularPrecio()* double
        }

        class ProductoBase {
            +getDescripcionDetallada() String
            +calcularPrecio() double
        }

        class ComboItem {
            -ItemMenu bebida
            -ItemMenu plato
            -ItemMenu acompanamiento
            -ItemMenu postreOpcional
            -double precioEspecialCombo
            +getDescripcionDetallada() String
            +calcularPrecio() double
        }

        class Pedido {
            -String id
            -String cliente
            -List~ItemMenu~ items
            -EstadoPedido estado
            -LocalDateTime fechaCreacion
            -double subtotal
            -double descuentoAplicado
            -double totalFinal
            -boolean pagado
            -MedioPago medioPago
            -LocalDateTime fechaPago
            +agregarItem(ItemMenu item) void
            +recalcularSubtotal() void
        }

        class ResumenTurno {
            -List~Pedido~ pedidosPagados
            -double totalRecaudado
            -Map~MedioPago, Double~ totalesPorMedioPago
        }
    }

    namespace patron {
        class AdicionDecorator {
            <<abstract>>
            #ItemMenu itemDecorado
            -double precioAdicion
            -String nombreAdicion
            +getDescripcionDetallada() String
            +calcularPrecio() double
        }

        class LecheAlmendraDecorator
        class ExtraShotEspressoDecorator
        class SalsaCarameloDecorator
        class QuesoExtraDecorator

        class EstrategiaPromocion {
            <<interface>>
            +getNombrePromocion()* String
            +esAplicable(LocalDateTime momento)* boolean
            +calcularDescuento(double subtotal, LocalDateTime momento)* double
        }

        class SinPromocionStrategy {
            +getNombrePromocion() String
            +esAplicable(LocalDateTime momento) boolean
            +calcularDescuento(double subtotal, LocalDateTime momento) double
        }

        class HappyHourStrategy {
            -double porcentajeDescuento
            -int horaInicio
            -int horaFin
            -boolean forzarSimulacion
            +getNombrePromocion() String
            +esAplicable(LocalDateTime momento) boolean
            +calcularDescuento(double subtotal, LocalDateTime momento) double
        }

        class PromoFinDeSemanaStrategy {
            -double porcentajeDescuento
            -boolean forzarSimulacion
            +getNombrePromocion() String
            +esAplicable(LocalDateTime momento) boolean
            +calcularDescuento(double subtotal, LocalDateTime momento) double
        }

        class ObservadorPedido {
            <<interface>>
            +getNombreEstacion()* String
            +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado)* void
        }

        class EstacionCocina {
            -List~String~ notificacionesRecibidas
            +getNombreEstacion() String
            +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
        }

        class EstacionCaja {
            -List~String~ notificacionesRecibidas
            +getNombreEstacion() String
            +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
        }

        class EstacionMesero {
            -List~String~ notificacionesRecibidas
            +getNombreEstacion() String
            +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
        }
    }

    namespace repositorio {
        class CatalogoRepositorio {
            -List~ItemMenu~ items
            +guardar(ItemMenu item) void
            +buscarPorCodigo(String codigo) Optional~ItemMenu~
            +listarPorTipo(TipoItem tipo) List~ItemMenu~
            +listarDisponibles() List~ItemMenu~
        }

        class PedidoRepositorio {
            -List~Pedido~ pedidosEnMemoria
            +guardar(Pedido pedido) void
            +buscarPorId(String id) Optional~Pedido~
            +listarTodos() List~Pedido~
            +listarPagados() List~Pedido~
        }
    }

    namespace servicio {
        class DisponibilidadException

        class PersonalizacionServicio {
            +validarDisponibilidad(ItemMenu item) void
            +aplicarAdiciones(ItemMenu base, List~String~ codigosAdicion) ItemMenu
            +aplicarAdicionesConItems(ItemMenu base, List~ItemMenu~ adicionesSeleccionadas) ItemMenu
        }

        class ComboServicio {
            -PersonalizacionServicio personalizacionServicio
            +crearComboPasoAPaso(...) ComboItem
        }

        class NotificacionServicio {
            -List~ObservadorPedido~ observadores
            -List~String~ logGlobalNotificaciones
            +suscribir(ObservadorPedido observador) void
            +desuscribir(ObservadorPedido observador) void
            +notificarCambioEstado(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
        }

        class PedidoServicio {
            -PedidoRepositorio pedidoRepositorio
            -PersonalizacionServicio personalizacionServicio
            -NotificacionServicio notificacionServicio
            -EstrategiaPromocion estrategiaPromocion
            +crearPedido(String cliente) Pedido
            +agregarItemAPedido(String idPedido, ItemMenu item) void
            +cambiarEstadoPedido(String idPedido, EstadoPedido nuevoEstado) void
            +aplicarPromocion(Pedido pedido, LocalDateTime momento) void
            +registrarPago(String idPedido, MedioPago medioPago) Pedido
            +obtenerHistorialPedidos() List~Pedido~
            +generarCuadreTurno() ResumenTurno
        }

        class CafeteriaNucleo {
            -CatalogoRepositorio catalogoRepositorio
            -PedidoRepositorio pedidoRepositorio
            -PersonalizacionServicio personalizacionServicio
            -ComboServicio comboServicio
            -NotificacionServicio notificacionServicio
            -PedidoServicio pedidoServicio
            -EstacionCocina estacionCocina
            -EstacionCaja estacionCaja
            -EstacionMesero estacionMesero
            +crearProducto(...) ProductoBase
            +actualizarProducto(...) ItemMenu
            +listarCatalogo() List~ItemMenu~
            +personalizarProducto(String codigoBase, List~String~ codigosAdicion) ItemMenu
            +personalizarConItems(String codigoBase, List~ItemMenu~ adiciones) ItemMenu
            +crearYRegistrarCombo(...) ComboItem
            +iniciarPedido(String cliente) Pedido
            +agregarItem(String idPedido, ItemMenu item) void
            +cambiarEstado(String idPedido, EstadoPedido nuevoEstado) void
            +configurarPromocion(EstrategiaPromocion estrategia) void
            +pagarPedido(String idPedido, MedioPago medioPago) Pedido
            +historialPedidos() List~Pedido~
            +cuadreTurno() ResumenTurno
        }
    }

    namespace vista {
        class Main {
            +main(String[] args)$ void
        }

        class ConsolaApp {
            -CafeteriaNucleo nucleo
            +ejecutar() void
        }

        class VentanaApp {
            -CafeteriaNucleo nucleo
            -Pedido pedidoActual
            -refrescarCatalogoYCombos() void
        }
    }

    ItemMenu --> TipoItem
    ProductoBase --|> ItemMenu
    ComboItem --|> ItemMenu
    ComboItem --> ItemMenu : componentes
    Pedido --> EstadoPedido
    Pedido --> MedioPago
    Pedido --> ItemMenu : contiene
    ResumenTurno --> Pedido : resume

    AdicionDecorator --|> ItemMenu
    AdicionDecorator o-- ItemMenu : decora
    LecheAlmendraDecorator --|> AdicionDecorator
    ExtraShotEspressoDecorator --|> AdicionDecorator
    SalsaCarameloDecorator --|> AdicionDecorator
    QuesoExtraDecorator --|> AdicionDecorator

    SinPromocionStrategy ..|> EstrategiaPromocion
    HappyHourStrategy ..|> EstrategiaPromocion
    PromoFinDeSemanaStrategy ..|> EstrategiaPromocion

    EstacionCocina ..|> ObservadorPedido
    EstacionCaja ..|> ObservadorPedido
    EstacionMesero ..|> ObservadorPedido

    CatalogoRepositorio --> ItemMenu
    PedidoRepositorio --> Pedido

    PersonalizacionServicio --> AdicionDecorator : crea
    PersonalizacionServicio ..> DisponibilidadException : lanza
    ComboServicio --> PersonalizacionServicio
    ComboServicio --> ComboItem : crea
    NotificacionServicio --> ObservadorPedido : notifica
    PedidoServicio --> PedidoRepositorio
    PedidoServicio --> PersonalizacionServicio
    PedidoServicio --> NotificacionServicio
    PedidoServicio --> EstrategiaPromocion : usa

    CafeteriaNucleo --> CatalogoRepositorio
    CafeteriaNucleo --> PedidoRepositorio
    CafeteriaNucleo --> PersonalizacionServicio
    CafeteriaNucleo --> ComboServicio
    CafeteriaNucleo --> NotificacionServicio
    CafeteriaNucleo --> PedidoServicio
    CafeteriaNucleo --> EstacionCocina
    CafeteriaNucleo --> EstacionCaja
    CafeteriaNucleo --> EstacionMesero

    Main --> CafeteriaNucleo
    Main --> ConsolaApp
    Main --> VentanaApp
    ConsolaApp --> CafeteriaNucleo
    VentanaApp --> CafeteriaNucleo
```