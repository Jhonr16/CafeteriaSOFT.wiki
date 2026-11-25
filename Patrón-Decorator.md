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