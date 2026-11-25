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
<img width="1038" height="741" alt="casos de uso" src="https://github.com/user-attachments/assets/fd3d33fe-8dd9-4ca9-a659-678cf6c52c0c" />

---
## Patrón Decorator (Personalización de Productos)

```mermaid
classDiagram
    direction TB

    class PersonalizacionServicio {
        <<Client>>
        +validarDisponibilidad(ItemMenu item) void
        +aplicarAdiciones(ItemMenu base, List~String~ codigosAdicion) ItemMenu
        +aplicarAdicionesConItems(ItemMenu base, List~ItemMenu~ adicionesSeleccionadas) ItemMenu
    }

    class ItemMenu {
        <<Component>>
        -String codigo
        -String nombre
        -double precioBase
        -TipoItem tipo
        -boolean disponible
        +getDescripcionDetallada()* String
        +calcularPrecio()* double
    }

    class ProductoBase {
        <<ConcreteComponent>>
        +getDescripcionDetallada() String
        +calcularPrecio() double
    }

    class ComboItem {
        <<ConcreteComponent>>
        -ItemMenu bebida
        -ItemMenu plato
        -ItemMenu acompanamiento
        -ItemMenu postreOpcional
        -double precioEspecialCombo
        +getDescripcionDetallada() String
        +calcularPrecio() double
    }

    class AdicionDecorator {
        <<Decorator>>
        #ItemMenu itemDecorado
        -double precioAdicion
        -String nombreAdicion
        +getDescripcionDetallada() String
        +calcularPrecio() double
    }

    class LecheAlmendraDecorator {
        <<ConcreteDecorator>>
        +LecheAlmendraDecorator(ItemMenu itemDecorado)
    }

    class ExtraShotEspressoDecorator {
        <<ConcreteDecorator>>
        +ExtraShotEspressoDecorator(ItemMenu itemDecorado)
    }

    class SalsaCarameloDecorator {
        <<ConcreteDecorator>>
        +SalsaCarameloDecorator(ItemMenu itemDecorado)
    }

    class QuesoExtraDecorator {
        <<ConcreteDecorator>>
        +QuesoExtraDecorator(ItemMenu itemDecorado)
    }

    PersonalizacionServicio ..> ItemMenu : envuelve
    PersonalizacionServicio ..> AdicionDecorator : instancia
    ProductoBase --|> ItemMenu
    ComboItem --|> ItemMenu
    AdicionDecorator --|> ItemMenu
    AdicionDecorator o-- ItemMenu : itemDecorado
    LecheAlmendraDecorator --|> AdicionDecorator
    ExtraShotEspressoDecorator --|> AdicionDecorator
    SalsaCarameloDecorator --|> AdicionDecorator
    QuesoExtraDecorator --|> AdicionDecorator
```
## Patrón Strategy (Promociones Dinámicas)

```mermaid
classDiagram
    direction TB

    class CafeteriaNucleo {
        <<Client>>
        +configurarPromocion(EstrategiaPromocion estrategia) void
    }

    class PedidoServicio {
        <<Context>>
        -EstrategiaPromocion estrategiaPromocion
        +setEstrategiaPromocion(EstrategiaPromocion estrategia) void
        +aplicarPromocion(Pedido pedido, LocalDateTime momento) void
    }

    class EstrategiaPromocion {
        <<Strategy>>
        +getNombrePromocion()* String
        +esAplicable(LocalDateTime momento)* boolean
        +calcularDescuento(double subtotal, LocalDateTime momento)* double
    }

    class SinPromocionStrategy {
        <<ConcreteStrategy>>
        +getNombrePromocion() String
        +esAplicable(LocalDateTime momento) boolean
        +calcularDescuento(double subtotal, LocalDateTime momento) double
    }

    class HappyHourStrategy {
        <<ConcreteStrategy>>
        -double porcentajeDescuento
        -int horaInicio
        -int horaFin
        -boolean forzarSimulacion
        +getNombrePromocion() String
        +esAplicable(LocalDateTime momento) boolean
        +calcularDescuento(double subtotal, LocalDateTime momento) double
    }

    class PromoFinDeSemanaStrategy {
        <<ConcreteStrategy>>
        -double porcentajeDescuento
        -boolean forzarSimulacion
        +getNombrePromocion() String
        +esAplicable(LocalDateTime momento) boolean
        +calcularDescuento(double subtotal, LocalDateTime momento) double
    }

    class Pedido {
        -double subtotal
        -double descuentoAplicado
        -double totalFinal
        +recalcularSubtotal() void
    }

    CafeteriaNucleo --> PedidoServicio : configura estrategia
    PedidoServicio o-- EstrategiaPromocion : estrategiaPromocion
    PedidoServicio ..> Pedido : aplica descuento
    SinPromocionStrategy ..|> EstrategiaPromocion
    HappyHourStrategy ..|> EstrategiaPromocion
    PromoFinDeSemanaStrategy ..|> EstrategiaPromocion
```
## Patrón Observer (Notificaciones a Estaciones)

```mermaid
classDiagram
    direction TB

    class PedidoServicio {
        <<Client>>
        -NotificacionServicio notificacionServicio
        +crearPedido(String cliente) Pedido
        +cambiarEstadoPedido(String idPedido, EstadoPedido nuevoEstado) void
    }

    class NotificacionServicio {
        <<Subject>>
        -List~ObservadorPedido~ observadores
        -List~String~ logGlobalNotificaciones
        +suscribir(ObservadorPedido observador) void
        +desuscribir(ObservadorPedido observador) void
        +notificarCambioEstado(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
    }

    class ObservadorPedido {
        <<Observer>>
        +getNombreEstacion()* String
        +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado)* void
    }

    class EstacionCocina {
        <<ConcreteObserver>>
        -List~String~ notificacionesRecibidas
        +getNombreEstacion() String
        +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
    }

    class EstacionCaja {
        <<ConcreteObserver>>
        -List~String~ notificacionesRecibidas
        +getNombreEstacion() String
        +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
    }

    class EstacionMesero {
        <<ConcreteObserver>>
        -List~String~ notificacionesRecibidas
        +getNombreEstacion() String
        +actualizar(Pedido pedido, EstadoPedido estadoAnterior, EstadoPedido nuevoEstado) void
    }

    PedidoServicio --> NotificacionServicio : dispara evento
    NotificacionServicio o-- ObservadorPedido : observadores
    EstacionCocina ..|> ObservadorPedido
    EstacionCaja ..|> ObservadorPedido
    EstacionMesero ..|> ObservadorPedido
```
## Diagrama de Secuencia - Flujo Principal de Pedido

```mermaid
sequenceDiagram
    actor Operador
    participant Vista as VentanaApp / ConsolaApp
    participant Nucleo as CafeteriaNucleo
    participant Pers as PersonalizacionServicio
    participant Dec as AdicionDecorator
    participant PedServ as PedidoServicio
    participant Strat as EstrategiaPromocion
    participant Notif as NotificacionServicio
    participant Est as EstacionCocina / Caja / Mesero

    Note over Operador,Est: 1. Crear pedido (Observer)
    Operador->>Vista: Iniciar pedido("Laura")
    Vista->>Nucleo: iniciarPedido("Laura")
    Nucleo->>PedServ: crearPedido("Laura")
    PedServ->>Notif: notificarCambioEstado(pedido, null, CREADO)
    Notif->>Est: actualizar(pedido, null, CREADO)
    PedServ-->>Vista: Pedido (PED-101)

    Note over Operador,Est: 2. Personalizar producto (Decorator)
    Operador->>Vista: Elegir BEB01 + [ADD_ALMENDRA, ADD_SHOT]
    Vista->>Nucleo: personalizarProducto("BEB01", adiciones)
    Nucleo->>Pers: aplicarAdiciones(base, codigos)
    Pers->>Pers: validarDisponibilidad(base)
    Pers->>Dec: envolver con LecheAlmendra y ExtraShot
    Pers-->>Vista: itemPersonalizado

    Note over Operador,Est: 3. Agregar ítem y aplicar promoción (Strategy)
    Vista->>Nucleo: agregarItem("PED-101", itemPersonalizado)
    Nucleo->>PedServ: agregarItemAPedido("PED-101", itemPersonalizado)
    PedServ->>Dec: calcularPrecio()
    Dec-->>PedServ: 11000.0
    PedServ->>Strat: calcularDescuento(subtotal, now)
    Strat-->>PedServ: descuento
    PedServ-->>Vista: totalFinal actualizado

    Note over Operador,Est: 4. Cambiar estado y notificar (Observer)
    Operador->>Vista: Cambiar estado a EN_PREPARACION
    Vista->>Nucleo: cambiarEstado("PED-101", EN_PREPARACION)
    Nucleo->>PedServ: cambiarEstadoPedido("PED-101", EN_PREPARACION)
    PedServ->>Notif: notificarCambioEstado(pedido, CREADO, EN_PREPARACION)
    loop Para cada observador suscrito
        Notif->>Est: actualizar(pedido, CREADO, EN_PREPARACION)
    end
    PedServ-->>Vista: Confirmación
```







