# Prueba técnica de aseguramiento de la calidad (QA) – Ceiba

Solución de la prueba técnica de QA. Incluye la planeación, el diseño de casos de prueba, las pruebas de API, las pruebas de rendimiento, el reporte de hallazgos y las conclusiones.

| Sistema bajo prueba | Tipo de prueba | Herramienta |
|---|---|---|
| [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html) | API: ciclo CRUD, casos negativos y de borde | Postman |
| Restful Booker – `GET /booking` | Rendimiento (prueba de carga) | Apache JMeter 5.6.3 |
| [SauceDemo](https://www.saucedemo.com) | UI funcional (ejecución manual) | Google Chrome |

## Estructura del repositorio

```
PruebaTecnicaQA/
├── API/             Colección y ambiente de Postman
├── Documentacion/   Estrategia, casos de prueba, hallazgos (Excel), evidencias de UI,
│                    análisis de rendimiento, conclusiones y notas
├── Performance/     Plan de JMeter (.jmx), resultados (.jtl), log y reporte HTML (reporte.zip)
├── Pipeline/        Nota: no implementado en esta entrega
├── Reportes/        Reporte de hallazgos y evidencias de API y rendimiento (Word y PDF)
├── UI/              Nota: casos ejecutados de forma manual
└── README.md
```

## Documentación

| Documento | Contenido |
|---|---|
| `Documentacion/Estrategia de pruebas` (Word y PDF) | Objetivo, alcance, matriz de riesgos, priorización, herramientas y criterios de entrada y salida |
| `Documentacion/Set de pruebas_CEIBA.xlsx` | Casos positivos, negativos y de borde, con priorización y resultados de ejecución |
| `Documentacion/Reporte de hallazgos_CEIBA.xlsx` | Seguimiento de los 7 hallazgos con severidad, evidencia y log |
| `Documentacion/Evidencias ejecucion manual UI` (Word y PDF) | Ejecución manual de los 8 casos de UI con capturas de pantalla |
| `Documentacion/Analisis de rendimiento.docx` | Configuración, métricas, comportamiento del servicio y conclusión de la prueba de carga |
| `Documentacion/Analisisy Feedback` (Word y PDF) | Respuestas a las preguntas de feedback y lecciones aprendidas |
| `Documentacion/NotasAclaratorias` (Word y PDF) | Alcance entregado, componentes no entregados y situaciones encontradas |

## Reportes y evidencias

| Archivo | Contenido |
|---|---|
| `Reportes/Reporte de hallazgos_CEIBA` (Word y PDF) | Ficha de cada uno de los 7 hallazgos con su captura de evidencia |
| `Reportes/Evidencias de ejecucion API y rendimiento` (Word y PDF) | Ejecución de la colección de Postman (17 de 17), casos de borde y dashboard de JMeter |

## Requisitos

- [Postman](https://www.postman.com/downloads/) (aplicación de escritorio)
- [Apache JMeter 5.6.x](https://jmeter.apache.org/download_jmeter.cgi) y Java 8 o superior
- Google Chrome (para la ejecución manual de la UI)

## Cómo ejecutar las pruebas de API

1. Abrir Postman y seleccionar **Import**.
2. Importar los dos archivos de la carpeta `API/`: la colección y el ambiente.
3. Arriba a la derecha, seleccionar el ambiente **RestfulBooker**.
4. Abrir `https://restful-booker.herokuapp.com/booking` en el navegador una vez para activar el servidor (warm-up).
5. Sobre la colección, seleccionar **Run** y ejecutar.

**Resultado esperado:** 17 pruebas exitosas en el ciclo CRUD. La carpeta **CasosDeBorde** se ejecuta aparte y sirve para observar la respuesta de la API ante datos inválidos.

### Qué valida la colección

| Petición | Validación |
|---|---|
| 1. Obtener token | Status 200 y token generado (se guarda en una variable) |
| 2. Crear reserva | Status 200, tiempo de respuesta menor a 3 s, `bookingid` numérico, campos obligatorios y datos enviados = datos recibidos. El `bookingid` se guarda en una variable dinámica |
| 3. Consultar reserva | Status 200 y datos iguales a los creados |
| 4. Actualizar reserva | Status 200 y datos actualizados (requiere token) |
| 5. Validar actualización | Los cambios quedaron guardados (persistencia) |
| 6. Actualizar sin token | Status 403 (caso negativo de seguridad) |
| 7. Eliminar reserva | Status 201, según la documentación de la API (limpieza de datos) |
| 8. Validar eliminación | Status 404: la reserva ya no existe |
| 9. Consultar id inexistente | Status 404 (manejo de errores) |

## Cómo ejecutar la prueba de rendimiento

Configuración: 10 usuarios virtuales, ramp-up de 30 segundos y duración de 2 minutos sobre `GET /booking`.

**Para ver el reporte ya generado:** descargar `Performance/reporte.zip`, descomprimirlo y abrir `index.html` en el navegador (tabla **Statistics**).

**Para ejecutar la prueba de nuevo:**

1. Abrir `https://restful-booker.herokuapp.com/booking` en el navegador para activar el servidor (warm-up).
2. Abrir una consola (CMD) en la carpeta `Performance/`.
3. Ejecutar (ajustando la ruta de JMeter):

```
<ruta-de-jmeter>\bin\jmeter.bat -n -t CargaGETBooking.jmx -l resultados.jtl -e -o reporte
```

4. Abrir `Performance/reporte/index.html` en el navegador y revisar la tabla **Statistics**.

| Parámetro | Significado |
|---|---|
| `-n` | Ejecuta sin interfaz gráfica (forma recomendada para pruebas de carga) |
| `-t` | Plan de prueba que se ejecuta |
| `-l` | Archivo donde se guardan los resultados |
| `-e -o` | Genera el reporte HTML en la carpeta indicada |

## Resultados

**API:** 17 de 17 pruebas exitosas en el ciclo CRUD.

**UI (manual):** 8 casos ejecutados: 6 exitosos y 2 fallidos (HAL-04 y HAL-07).

**Rendimiento:**

| Métrica | Valor |
|---|---|
| Peticiones totales | 14.370 |
| Tiempo promedio | 73,97 ms |
| P90 / P95 | 75 ms / 76 ms |
| Throughput | 119,79 peticiones por segundo |
| % de errores | 0,00 % |

**Conclusión:** el endpoint soporta adecuadamente la carga definida.

**Hallazgos:**

| ID | Hallazgo | Severidad |
|---|---|---|
| HAL-01 | La API acepta una reserva con precio negativo | Alta |
| HAL-02 | La API acepta una reserva con nombre vacío | Media |
| HAL-03 | La API acepta una fecha de salida anterior a la de entrada | Media |
| HAL-04 | El subtotal del checkout se muestra con decimales de más | Media |
| HAL-05 | Eliminar una reserva responde 201 en lugar de 200 o 204 | Baja |
| HAL-06 | Crear una reserva responde 200 en lugar de 201 | Baja |
| HAL-07 | El checkout permite completar una compra con el carrito vacío | Media |

## Decisiones técnicas

1. **Postman para la API:** permite validar status, estructura y datos con scripts cortos, encadenar peticiones con variables y ejecutar toda la colección con el Runner.
2. **`bookingid` dinámico:** se guarda en una variable de colección después de crear la reserva y lo reutilizan las peticiones siguientes, sin valores escritos a mano.
3. **Limpieza de datos:** el flujo CRUD elimina la reserva que crea.
4. **Warm-up antes de medir:** el servidor gratuito se suspende cuando no se usa, y la primera respuesta lenta distorsionaría las métricas.
5. **JMeter en modo consola:** es la forma recomendada para pruebas de carga y evitó errores de compatibilidad de la interfaz gráfica con Java 27.
6. **UI manual:** los 8 casos de UI se ejecutaron de forma manual, con evidencia, y con la página en su idioma original (la traducción automática del navegador rompía el checkout). La automatización queda como mejora (ver `Documentacion/NotasAclaratorias.docx`).

## Componentes no incluidos en esta entrega

- **Automatización UI:** ver `UI/README.md`.
- **Pipeline CI/CD:** ver `Pipeline/README.md`.
