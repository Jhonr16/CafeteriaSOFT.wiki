## 1. Requisitos Funcionales (RF)

* **RF01: Gestión de Catálogo de Productos**
  El sistema debe permitir listar, consultar y filtrar los productos base disponibles (bebidas y platos) junto con sus precios actualizados y las adiciones opcionales asociadas[cite: 2].

* **RF02: Personalización de Productos con Adiciones**
  El usuario debe poder agregar una o varias adiciones (ej. leche vegetal, tocineta, aderezos) a cualquier producto base, recalculando automáticamente el costo total e incorporando los cambios en la descripción del ítem[cite: 2].

* **RF03: Ensamblaje de Combos Paso a Paso**
  El sistema debe permitir construir combos configurables guiando al usuario paso a paso (selección de bebida, plato principal, acompañamiento y postre opcional) y aplicando el precio especial de paquete[cite: 2].

* **RF04: Creación y Gestión de Pedidos**
  El usuario debe poder iniciar un nuevo pedido, agregarle múltiples productos (simples, personalizados o combos), consultar el detalle acumulado y registrar el cambio de estado del pedido (`CREADO`, `EN_PREPARACION`, `LISTO_PARA_ENTREGA`, `PAGADO`)[cite: 2].

* **RF05: Notificación Automática a Estaciones Operativas**
  Cada vez que un pedido cambie de estado, el sistema debe notificar automáticamente a las estaciones correspondientes (**Cocina**, **Caja** y **Mesero**) enviando el mensaje y los detalles específicos de la orden[cite: 2].

* **RF06: Aplicación Dinámica de Promociones**
  El sistema debe evaluar de forma automática o simulada las reglas de descuento vigentes según el horario o el día de la semana (ej. *Happy Hour* o promociones especiales) al momento de calcular el total del pedido[cite: 2].

* **RF07: Consulta de Ventas y Cierre de Turno**
  El sistema debe permitir visualizar el reporte de los pedidos pagados y el consolidado total de recaudación de la sesión actual de trabajo[cite: 2].

* **RF08: Control y Validación de Stock o Disponibilidad**
  El sistema debe verificar que los productos base o elementos seleccionados se encuentren activos y disponibles dentro del menú configurable antes de permitir su adición al pedido[cite: 2].

* **RF09: Registro del Historial de Pedidos**
  El sistema debe mantener un registro estructurado de los pedidos procesados en la memoria de la aplicación para permitir su consulta posterior durante el turno activo[cite: 2].

* **RF10: Simulación de Medios de Pago**
  El sistema debe permitir registrar la transacción de pago de un pedido seleccionando un medio de pago simulado (ej. efectivo, tarjeta o transferencia), cambiando el estado final de la orden a pagada[cite: 1, 2].
