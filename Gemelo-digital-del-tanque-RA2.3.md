# Gemelo digital del tanque de RA2.3

El banco de RA2.3 representa tres sensores discretos y cinco condiciones de nivel. El gemelo utiliza el ESP32 original y adapta la visualización de CODESYS. Como los DIP y pulsadores no están disponibles en el banco actual, las pruebas envían las entradas por USB. Una orden IoT sustituye temporalmente la combinación efectiva que usa la lógica. El ESP32 conserva la entrada de origen y devuelve el estado aplicado.

## Diseño

```mermaid
flowchart LR
    DIP["GPIO de RA2.3<br/>DIP y botones cuando estén conectados"] -.-> MCU["ESP32<br/>Lógica de nivel"]
    MCU --> LED["LEDs H1–H5<br/>Sistema activo"]
    MCU <-->|"Modbus RTU por USB<br/>FC04 lectura · FC06 mando"| GW["Puente en el PC"]
    GW -->|"Modbus TCP local · FC04"| HMI["HMI CODESYS"]
    DEMO["Consola de prueba<br/>B1–B3, START, STOP"] --> GW
    GW -->|"HTTPS · estado confirmado"| UB["Ubidots STEM"]
    UB -->|"HTTPS · comando-nivel"| GW
```

![Montaje de referencia con ESP32, interruptores DIP y LEDs](https://raw.githubusercontent.com/Limao0521/industrial-iot-tank-monitoring/main/docs/images/esp32-physical-prototype.jpg)

*Figura 1. Montaje original de RA2.3. En la prueba actual se reutiliza el ESP32 y se envían por USB las señales que proporcionaban los DIP y pulsadores.*

La lógica conserva la tabla de verdad de [RA2.3](Home-Tank-monitoring). Con el sistema activo, `000` enciende H4 (vacío), `100` H2 (bajo), `110` H1 (correcto) y `111` H3 (alto). Las combinaciones `001`, `010`, `011` y `101` encienden H5 (inconsistencia). STOP desactiva las cinco salidas.

## Implementación

- **ESP32.** El firmware aplica la tabla de verdad y actualiza los GPIO de salida. La entrada puede proceder de GPIO conectados o de mensajes de prueba USB. El servidor RTU usa unidad 1, 19 200 baudios, 8 bits, paridad par y un bit de parada. El PC posee el único puerto COM.
- **CODESYS.** Se reutilizó el dibujo del tanque y los indicadores. El programa `Twin_Poll` lee los registros de entrada del puente en `127.0.0.1:1502`. Los indicadores B1–B3 muestran las entradas efectivas. Los antiguos controles de simulación se convirtieron en indicadores, incluidos Enlace Modbus y Mando remoto. Si se pierde el enlace, se apagan los indicadores de proceso y de comunicación.
- **Ubidots.** El puente envía telemetría por HTTPS y consulta órdenes en `comando-nivel`. El tablero puede mostrar la máscara de origen, la efectiva, el estado H, el permiso local y el indicador de entradas por serie. El token se introduce en el equipo que ejecuta el puente. El estado remoto se obtiene de la realimentación del ESP32.

### Registros Modbus

| Función | Offset desde cero | Contenido |
|---|---:|---|
| FC04 | 0 | Máscara de origen `B1 + 2·B2 + 4·B3` |
| FC04 | 1 | Máscara efectiva que usa la lógica |
| FC04 | 2 | Sistema activo, 0 o 1 |
| FC04 | 3 | Estado 0 apagado, 1 H1, 2 H2, 3 H3, 4 H4, 5 H5 |
| FC04 | 4 | Sustitución remota activa, 0 o 1 |
| FC04 | 5 | Permiso local para mando remoto, 0 o 1 |
| FC04 | 6 | Identificador del mapa `0xA231` |
| FC04 | 7 | Fuente, 0 GPIO o 1 entradas por USB |
| FC06, solo RTU | 0 | Comando 0 volver a la entrada de origen, 1 vacío, 2 bajo, 3 correcto, 4 alto |
| FC06, solo RTU | 1 | 0 selecciona GPIO. `0x0100 + máscara` selecciona entradas USB, con START en bit 3 y STOP en bit 4 |

La rama IoT requiere iniciar el puente con mando habilitado. El operador mantiene START dos segundos antes de enviar una orden. Solo se consideran órdenes nuevas de los últimos 15 segundos. Soltar START, activar STOP o llegar a 30 segundos desde la orden devuelve la lógica a las entradas de origen. STOP también deshabilita las salidas. Si se pierden los mensajes de prueba USB durante cinco segundos, el ESP32 borra las entradas emuladas y apaga las salidas. El puerto Modbus TCP solo acepta lecturas desde el PC.

## Validación

| Prueba | Criterio | Evidencia |
|---|---|---|
| Lógica RA2.3 | Las ocho combinaciones encienden el indicador previsto | Resultados históricos en la [wiki original](Home-Tank-monitoring) |
| Compilación | Firmware ESP32 y aplicación CODESYS generados | Verificación de compilación del gemelo |
| Puente | CRC, escrituras, frescura de órdenes y lectura TCP verificadas | 16 pruebas automatizadas |
| ESP32 a puente TCP | Leer H1 por TCP con entrada 110 y START por USB | FC04 devolvió fuente 110, efectiva 110, H1 y origen USB |
| ESP32 real con entradas USB | Ocho combinaciones y prioridad de STOP | 8/8 respuestas FC04 esperadas. START y STOP simultáneos devolvieron estado 0 |
| Mando Modbus local | Orden 4 con fuente 110, regreso al soltar START | ESP32 devolvió efectiva 111 y H3, después efectiva 110 y H1 |
| Puente IoT con API simulada | La orden llega a COM9 y la telemetría refleja el estado aplicado | Orden 4 produjo H3 en el ESP32 real y el puente generó el reporte con efectiva 111. Prueba sin cuenta Ubidots |
| Pérdida de entradas de prueba | Cinco segundos sin refresco apagan las salidas | ESP32 devolvió sistema inactivo, estado 0 |
| Banco a CODESYS Control Win | Leer por Modbus los registros del ESP32 desde la aplicación de la HMI | La copia de prueba compiló, se descargó y arrancó. Con el ESP32 en STOP, CODESYS leyó `GVL.ModbusOK = TRUE` y `GVL.SerialInputs = TRUE` a través de `127.0.0.1:1502`. La prueba en línea confirmó el enlace y el origen USB |
| Banco a Ubidots STEM | Publicar el mismo estado H y la misma máscara | Ubidots aceptó H1 con fuente y efectiva 110 desde COM9 |
| Ubidots STEM a banco | Leer una orden nueva y publicar la respuesta del ESP32 | La orden 4 llegó por la API v2 al ESP32. Ubidots aceptó H3, fuente 110, efectiva 111 y mando activo. STOP apagó las salidas |
| Tablero web | Abrir el dispositivo y guardar un tablero en STEM | La interfaz de dispositivos devolvió HTTP 402 y la creación del tablero falló. La verificación de telemetría y mando se realizó por la API |

Para repetir el ensayo mientras el tablero web devuelve HTTP 402, inicia el puente en modo de prueba con Ubidots habilitado. Usa `iot 4` para publicar la orden de nivel alto y `iot estado` para leer la respuesta guardada en Ubidots. La [guía de pruebas y entrega](https://github.com/Limao0521/industrial-iot-tank-monitoring/blob/main/digital-twin/docs/Validacion-y-entrega.md) detalla los pasos, resultados esperados y archivos de entrega.

[Código, arranque y configuración del tablero](https://github.com/Limao0521/industrial-iot-tank-monitoring/tree/main/digital-twin)

[Guion para la sustentación de cinco minutos](https://github.com/Limao0521/industrial-iot-tank-monitoring/blob/main/digital-twin/docs/Sustentacion-5-min.md)

### Referencias

- Hincapié Blandón, Morales Castaño, López Alzate y Gañán Gañán. *Conexión Arduino Modbus*, pp. 87–107. Se tomó como referencia la separación cliente/servidor y la verificación de lectura y escritura RTU. [Artículo](https://doi.org/10.23850/23899573.6062)
- [Documentación de ModbusFB de CODESYS](https://content.helpme-codesys.com/en/libs/ModbusFB/4.5.0.0/ModbusFB/Function-Blocks/Client/ClientTCP.html)
- [Telemetría por dispositivo](https://docs.ubidots.com/v1.6/reference/send-data-to-a-device) y [últimos valores del dispositivo](https://docs.ubidots.com/reference/get-device-last-values) en Ubidots.
