# Sistema de Gestion de cafeteriaSOFT

## 1. Requisitos Funcionales 

| ID | Requisito Funcional | Descripción |
| :--- | :--- | :--- |
| **RF01** | Catálogo de productos | El sistema debe mostrar los platos y bebidas disponibles, junto con sus precios al dia y las adiciones que se le pueden poner. |
| **RF02** | Personalización de productos | El usuario tiene que poder armar su producto agregandole la adicion de su preferencia, calculando la cuenta al instante y actualizando la descripcion. |
| **RF03** | Combos paso a paso | El sistema debe guiar al cliente paso a paso para armar su combo (eligiendo bebida, plato, acompañamiento y postre opcional) aplicándole el precio especial de paquete. |
| **RF04** | Creación y control de pedidos | Permitir armar una orden con varios productos, revisar el total y mover el pedido por sus diferentes estados (`CREADO`, `EN PREPARACION`, `LISTO` .). |
| **RF05** | Notificaciones a estaciones | Apenas un pedido cambie de estado, el sistema tiene que avisarle automáticamente a **Cocina**, **Caja** y **Mesero** con los datos de la orden. |
| **RF06** | Promociones dinámicas | El sistema debe aplicar de forma automática o simulada los descuentos por horario o día (como el *Happy Hour*, o , *all you can eat*) al momento de sacar la cuenta. |
| **RF07** | Cuadre de ventas y turno | Mostrar el reporte de los pedidos ya pagados y el total de la plata recogida en la sesión de trabajo actual. |
| **RF08** | Validación de disponibilidad | Verificar que los productos o adiciones que pida el cliente estén activos en el menú antes de dejarlos meter al pedido. |
| **RF09** | Historial de pedidos | Guardar en memoria la lista de los pedidos que se van procesando para poder consultarlos en cualquier momento del turno. |
| **RF10** | Simulación de pagos | Permitir registrar el pago de la orden eligiendo un medio  (efectivo, tarjeta o transferencia) para cerrar el ciclo del pedido. |

---

## 2. Requisitos No Funcionales 

| ID | Requisito No Funcional | Descripción |
| :--- | :--- | :--- |
| **RNF01** | Núcleo independiente | Toda la lógica del negocio debe estar aislada; la consola y la interfaz gráfica tienen que trabajar con el mismo núcleo sin duplicar código. |
| **RNF02** | Código extensible | Estructurar el código con patrones (*Decorator*, *Strategy*, *Observer*) para que meter nuevas adiciones, promos o estaciones sea crear clases nuevas sin dañar lo que ya sirve. |
| **RNF03** | Pruebas unitarias | Las clases clave y los patrones aplicados deben contar con sus pruebas unitarias para asegurar que todo corra bien. |
| **RNF04** | Desarrollado en Java y Git | Hecho en **Java** (JDK 27.0.1.1), ordenado por paquetes limpios y con el historial de commits de todo el equipo en el repositorio. |
| **RNF05** | Interfaz dual (Consola y GUI) | Montar la aplicación para que funcione tanto por consola (con menús ordenados) como en una interfaz gráfica sencilla. |
| **RNF06** | Arquitectura en capas | Mantener una separación definida entre modelos, servicios, repositorios, patrones y vistas sin enredar responsabilidades. |
| **RNF07** | Portabilidad | Que el ejecutable en Java corra sin líos en cualquier sistema operativo que tenga su entorno compatible instalado. |
| **RNF08** | Tiempos de respuesta | Las operaciones internas (cálculos, descuentos, avisos) deben resolverse al instante para que se sienta fluido. |
| **RNF09** | Compromiso en el repositorio | El historial de Git debe reflejar que todos trabajaron de forma constante, evitando que una sola persona cargue con todo a última hora. |
| **RNF10** | Buenas prácticas y UML | Usar nombres coherentes en Java (*UpperCamelCase*) y asegurar que los diagramas UML coincidan con el código real. |