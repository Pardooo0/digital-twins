# Migración de la caja negra a ESP32-C3 (avance al 2 de diciembre de 2026)

> **Para insertar en el informe.** Va dentro de la parte práctica, después de la validación con la Raspberry Pi
> (ya se hicieron las pruebas de mesa M4 y la prueba de campo M5). Las figuras están en
> `figuras/`: Fig15 (mapa de pines), Fig16 (fotografía de los módulos) y Fig20–21 (gemelo del tanque con la caja ESP32-C3). Las cifras salen de la bitácora
> `migracion_esp32.md` y de las evidencias en `docs/evidencias/2026-11-24`, `2026-11-25`, `2026-11-26`, `2026-11-30` y `2026-12-02`.
> Ajusta la numeración de secciones, figuras y tablas a la del informe.

## Motivación

La caja negra con Raspberry Pi 3 cumplió las pruebas de mesa y de campo, pero mostró tres limitaciones para
llevarla a bordo de un RPAS. La primera es que no tiene reloj de tiempo real: al arrancar sin señal GPS retoma
la última hora guardada, por lo que las primeras filas de una sesión deben corregirse después (bandera
`HORA_NO_SINC`). La segunda es que tarda alrededor de 30 s en arrancar el sistema operativo y el servicio de
registro. La tercera es su tamaño (85 × 56 mm) y su consumo (~2.5 W en reposo), que obligan a usar un power
bank. Por ello se decidió sustituir solo la computadora por un microcontrolador **ESP32-C3 Super Mini**, con
un **reloj de tiempo real DS3231** de pila de respaldo y un **adaptador microSD**. Se conservan el shield GPS
(u-blox NEO-6M) y el sensor DHT22, así como el formato de los datos.

## Hardware

| Componente | Modelo | Función |
|---|---|---|
| Microcontrolador | ESP32-C3 Super Mini (RISC-V a 160 MHz, 400 KB de RAM, 4 MB de flash, 22 × 18 mm) | Ejecuta el programa de registro |
| Placa de expansión | *ESP32-C3 SuperMini Expansion Board* | Da a cada GPIO una tira señal · VCC · GND; trae conector y cargador para batería LiPo |
| Reloj de tiempo real | DS3231 en placa ZS-042 (con EEPROM AT24C32) | Conserva la hora UTC con su pila cuando no hay GPS |
| Almacenamiento | Adaptador microSD por SPI, tarjeta de 8 GB en FAT32 | Guarda los CSV de cada sesión |
| GPS | Shield Duinopeak con u-blox NEO-6M (sin cambio) | Posición y hora UTC, 9600 baudios, NMEA |
| Temperatura y humedad | AM2302 / DHT22 (sin cambio) | Lectura cada 3 s |

Las conexiones se muestran en la **Figura 15** y los módulos en la **Figura 16**. El GPS entrega sus datos al
GPIO20 (UART1). La microSD usa el bus SPI (GPIO4 a GPIO7). El reloj usa el bus I²C (GPIO0 y GPIO1) y el DHT22,
el GPIO3. Se evitaron los pines de arranque del ESP32-C3 (GPIO2, GPIO8 y GPIO9); el LED azul (GPIO8) y el botón
BOOT (GPIO9), que ya trae la placa, sirven como indicador de estado y para cerrar la sesión.

La alimentación se dividió según lo que necesita cada módulo. El reloj y el DHT22 trabajan a **3.3 V**, que
entregan las tiras rojas de la placa de expansión; en el caso del reloj, además, a 5 V el circuito de la ZS-042
intentaría recargar la pila CR2032, que no es recargable. La microSD y el GPS se alimentan con **5 V** desde el
pin 5V de la Super Mini, porque el regulador AMS1117 del adaptador microSD necesita más de 3.3 V a la entrada.

*Figura 15. Mapa de pines de la caja negra con ESP32-C3 Super Mini sobre la placa de expansión.*
*Figura 16. Módulos de la caja negra: ESP32-C3 en la placa de expansión, DS3231, adaptador microSD, DHT22 y shield GPS.*

## Software

El programa se escribió en **MicroPython 1.29.0**. Se eligió en lugar de C++ con Arduino porque es el mismo
lenguaje de la versión con Raspberry Pi y del gemelo digital, lo que permitió reutilizar el parser NMEA, las
banderas de calidad y el formato del registro. Además, la lógica que no usa hardware corre igual en la PC y puede
probarse con pytest.

El programa separa el acceso al hardware (`hardware.py`) de la lógica: el bucle principal, el parser NMEA, la
elección de la hora, el armado de las filas y el registro. Las decisiones principales fueron:

- **Bucle sin hilos** cada 20 ms: lee lo que llega del GPS, lee el DHT22 cada 3 s y graba una fila por segundo.
- **Hora de cada fila:** la del GPS si tiene menos de 3 s de antigüedad (`fuente_hora = gps`); si no, la del
  DS3231 (`rtc`). El reloj se ajusta con el GPS en el primer fix y después cada hora. Si el DS3231 perdió la hora
  (bandera interna OSF), la fila lleva `HORA_NO_SINC`.
- **Coordenadas con enteros:** MicroPython en el ESP32-C3 usa flotantes de precisión simple, que introducían
  errores de hasta ~0.5 m en la longitud. Las coordenadas se calculan en diezmillonésimas de grado.
- **Integridad:** cada fila se escribe con `flush()` y `os.sync()`. Un *watchdog* reinicia la placa si el programa
  se traba 30 s, y ante una falla se anota el error y se abre una sesión nueva.
- **Compatibilidad:** el CSV conserva las mismas columnas y banderas que la versión con Pi; solo se agregó el
  valor `rtc` en `fuente_hora`. Las sesiones se numeran desde `sesion_1001` para no repetir las de la Pi.

## Pruebas y resultados

| Etapa | Prueba | Resultado |
|---|---|---|
| M1. Herramientas | Carga de MicroPython 1.29.0 en el ESP32-C3 | Chip ESP32-C3 rev. 0.4, 4 MB de flash; 171 KB de RAM libres y 2 MB de flash para archivos |
| M2. microSD | 200 filas del tamaño real del CSV con `flush()` + `os.sync()` | 33.5 ms por fila en promedio (p95 43.2 ms, máx. 125.1 ms), ~3 % del ciclo de 1 s; sin pérdidas |
| M2. GPS | Lectura de la UART durante 15 s (bajo techo) | 82 frases NMEA válidas, 0 con checksum incorrecto |
| M2. Los cuatro módulos | Diagnóstico con la placa soldada y montada en la placa de expansión | DS3231 en 0x68 (EEPROM en 0x57); DHT22: 24.9 °C y 56.6 %; GPS: 15 frases en 3 s; microSD: 7.78 GB |
| M2. Reloj | Ajuste con la hora UTC de la PC | Sin bandera OSF; avanza 5 s en 5 s |
| M3. Pruebas en la PC | 153 pruebas con pytest, incluida una simulación del bucle completo | Todas pasan; el CSV simulado tiene 0 errores en el verificador |
| M3. Programa completo | Sesión 1003 con los cuatro módulos (bajo techo, sin fix) | 60 filas en 59.7 s; 142 KB de RAM libres; 119 frases GPS válidas y 0 incorrectas; 0 fallas del DHT22; 0 errores del reloj |
| M3. Compatibilidad | Verificador de sesiones de la caja con Pi sobre el CSV copiado de la microSD | 60 filas válidas, 0 errores, 0 avisos |
| M4. Registro continuo | Sesión 1005, bajo techo (13:04–14:17 h, hora local) | **4394 filas en 73.2 min**, consecutivo sin saltos, 0 filas corruptas; intervalo entre filas de 0.72 a 1.29 s (media 1.000 s); DHT22 con lectura en todas las filas (antigüedad ≤ 3 s) |
| M4. Cortes de energía | 5 desconexiones de golpe (sesiones 1006 a 1009) | Todos los CSV terminan en una fila completa; 0 filas corruptas; la caja vuelve a grabar sola en ~17 s; el DS3231 conservó la hora en los 5 cortes (0 filas con `HORA_NO_SINC`) |
| M4. Cierre con el botón | Botón BOOT presionado 1 s (sesión 1010) | Metadatos cerrados con hora de cierre y 116 filas; 0 fallas del DHT22, del GPS y del reloj |
| M4. Verificador | `verificar_sesion.py` sobre las sesiones 1005 a 1010 | **4689 filas válidas, 0 errores**; 5 avisos de «sesión sin cerrar», uno por cada corte provocado |
| M5. Campo | Sesión 1014: caja en mano alrededor y por debajo del tanque elevado del ITSUR (5.1 min) | 310 filas; **primer fix a los 39 s**; 178 filas con posición válida (HDOP mediana 1.3, 8 satélites); verificador: **0 errores** |
| M5. Gemelo | Sesión 1014 sobre el modelo 3D del tanque (`gemelo/config_estructura2.yaml`) | El gemelo leyó el CSV sin cambios en el contrato; lecturas a una mediana de 2.5 m del centro del modelo; mapa y visor 3D (Figuras 20 y 21) |

Con estos resultados, el ESP32-C3 genera el mismo CSV que la Raspberry Pi y el gemelo digital puede leerlo sin
cambios. Sin fix, todas las filas quedaron con la hora del reloj (`fuente_hora = rtc`) y solo la bandera
`SIN_FIX`. En la versión con Pi, en cambio, esa situación producía horas no confiables.

En las pruebas de mesa (M4) la caja con ESP32-C3 cumplió los mismos criterios que la versión con Raspberry Pi
(1 h continua y 5 cortes de energía sin filas corruptas, 0 errores en el verificador) y además mejoró dos puntos:
no tuvo ningún hueco mayor a 1.3 s entre filas (la Pi llegó a tener huecos de hasta 8 s por las actualizaciones
automáticas del sistema operativo) y, gracias al DS3231, todas las sesiones empezaron con hora confiable aun
después de cada corte. El reloj interno del ESP32 se corrige con el DS3231 cada 10 min; en la primera corrección
la hora se ajustó 0.5 s, porque el DS3231 solo entrega segundos enteros.

En la prueba de campo (M5) la caja obtuvo fix a los 39 s y el gemelo digital procesó su sesión con el mismo código
que las sesiones de la Pi. La prueba mostró un detalle de la hora del GPS: en el primer minuto con fix iba 2 s
adelantada y luego retrocedió 2 s, porque el receptor NEO-6M usa un valor de fábrica de los segundos intercalares
hasta recibir el de los satélites (cada 12.5 min). Como el programa ajusta el DS3231 con el primer fix, el reloj
quedó ~2 s adelantado; el gemelo no se afecta porque calcula las duraciones con el reloj monotónico.

## Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| La microSD fallaba de forma intermitente | Placa sin pines soldados apoyada en la protoboard: contacto débil | Soldar tiras de pines y montar la placa en la placa de expansión |
| El reloj y el DHT22 no respondían, y sus líneas de datos parecían unidas entre sí | El VCC común de ambos quedó sin conexión: sus resistencias de pull-up unían las líneas y las llevaban a 0 | Asegurar la alimentación de 3.3 V; después el reloj respondió en sus direcciones correctas |
| El DHT22 no respondía | Causa probable: el mapa de pines mostraba el módulo como + · OUT · −, pero su serigrafía es GND · VCC · DAT | Conectarlo según la serigrafía; mapa corregido |
| La microSD no respondía con la placa de expansión | Causa probable: las tiras VCC de la placa dan 3.3 V, insuficientes para el regulador del adaptador | Alimentar la microSD y el GPS desde el pin 5V |
| Error de hasta ~0.5 m en las coordenadas | Flotantes de precisión simple en MicroPython | Conversión con enteros |
| El DS3231 marcaba el año 2000 | Reloj nunca puesto en hora (bandera OSF) | Ajuste con la hora UTC de la PC; con fix, el programa lo ajusta con el GPS |
| Hora del GPS 2 s adelantada en el primer minuto con fix | Valor de fábrica de los segundos intercalares en el NEO-6M | Pendiente: no ajustar el DS3231 con el primer fix (esperar ≥ 15 min de fix o exigir una diferencia > 3 s) |

## Trabajo pendiente

- Medir o cambiar la pila del DS3231 (está puesta, pero no lo respalda): conservó la hora en los cortes de M4 (15–30 s), pero la perdió tras dos días sin energía
  (2026-12-02); el programa lo detectó y marcó las filas con `HORA_NO_SINC`, y el reloj se volvió a ajustar.
- Medir el consumo y la masa de la caja con ESP32-C3 y compararlos con la versión con Raspberry Pi.
- Firmware: no ajustar el DS3231 con la hora del GPS hasta que el receptor tenga los segundos intercalares.
- Sesión de campo más larga y nueva captura fotográfica con la caja a bordo de un dron con capacidad de carga
  (plan en `docs/plan_captura_dron_esp32.md`).
