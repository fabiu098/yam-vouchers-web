# YAM CONECTA Vouchers 2.2.2 · Estabilidad Bluetooth e impresión

- Se administra una sola generación de sesión BLE por impresora.
- Se eliminan los listeners BLE anteriores antes de registrar una nueva conexión, evitando que eventos antiguos afecten una sesión recién reconectada.
- La detección de desconexión invalida la sesión activa y permite que el mecanismo de reconexión automática la recupere.
- Se añade recuperación al volver a primer plano y al regresar desde segundo plano.
- La reconexión usa intervalos progresivos para evitar intentos continuos y consumo innecesario.
- La desconexión manual desactiva la reconexión inmediata hasta que el usuario vuelva a conectar.
- Los errores de transporte BLE durante el envío invalidan la conexión para permitir su recuperación. No se reenvía automáticamente un trabajo de impresión que pudo quedar parcial.
- ESC/POS usa bloques moderados de hasta 200 bytes y pequeñas cesiones periódicas al sistema BLE para reducir ráfagas sobre el búfer de la impresora.
- Se ajusta la altura de las filas de planes a un tamaño intermedio y más legible, conservando el botón IMPRIMIR fijo.
- No se modifican Firebase, sus reglas ni el esquema de sincronización.

**Pruebas pendientes:** compilación Android firmada y pruebas físicas con la YHD-58E. La velocidad real depende también del búfer, firmware, papel, densidad y mecanismo térmico de la impresora.

## Ajustes visuales 2.2.2
- Se recupera el indicador de déficit de conciliación en cada fila de plan, con su antigüedad cuando corresponde.
- Los planes agotados se distinguen con un fondo rojo translúcido y borde rojo, manteniendo el texto legible.
- Las filas disponibles usan fondos coloridos por plan; se aumenta el tamaño de duración, existencias y precio.
- El botón general IMPRIMIR queda centrado horizontalmente.
- Las opciones de Configuración se presentan como tarjetas de colores, con mayor altura, tipografía y contraste.
