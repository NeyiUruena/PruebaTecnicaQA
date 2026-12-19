# UI – SauceDemo

Los casos de UI se **ejecutaron de forma manual** en Google Chrome, con la página en su idioma original. Las capturas de cada caso están en `Documentacion/Evidencias ejecucion manual UI` (Word y PDF) y los resultados en `Documentacion/Set de pruebas_CEIBA.xlsx`, hoja **UI**.

| Caso | Escenario | Estado | Hallazgo |
|---|---|---|---|
| EP-01_UI | Compra del producto más barato y el más caro | Falló | HAL-04 |
| EP-02_UI | Agregar 3 productos y eliminar el más caro | Pasó | – |
| EP-03_UI | Checkout sin datos | Pasó | – |
| EP-04_UI | Login con contraseña incorrecta | Pasó | – |
| EP-05_UI | Ordenar de Z a A | Pasó | – |
| EP-06_UI | Checkout con 1 solo producto | Pasó | – |
| EP-07_UI | Carrito con los 6 productos | Pasó | – |
| EP-08_UI | Checkout con el carrito vacío | Falló | HAL-07 |

## ¿Por qué no se automatizó?

Mi nivel en automatización UI es básico. Preferí entregar los componentes que puedo sustentar con seguridad y ejecutar estos casos manualmente. La automatización con **Python + Selenium + pytest** queda como la siguiente mejora, empezando por los casos de prioridad alta, con selección dinámica de productos por precio y esperas explícitas.
