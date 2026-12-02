# Evidencias de las pruebas

Capturas, fotos y registros de cada prueba, para el informe de residencia. Los datos pesados (fotos del
dron, salidas de OpenDroneMap, CSV de la caja negra y los HTML del gemelo) no se suben a Git: están en
`gemelo/datos/` y `gemelo/salidas/`, y se regeneran con los comandos de `CLAUDE.md`.

## 2026-11-23 — GPS de la caja negra (fase 1)

| Archivo | Qué muestra |
|---|---|
| `01_gps_shield_conexion_inicial.jpeg` | Shield GPS Duinopeak (u-blox NEO-6M) conectado a la Pi: LED PWR encendido, antena SMA. |
| `02_gps_jumpers_cable_en_pin3.jpeg` | Bloque de jumpers `RX · DIGITAL · TX`: el cable estaba en el pin 3 (RX del GPS); el GPS habla por el pin 2. Al moverlo, llegaron las tramas NMEA y después el primer fix (ver `CLAUDE.md`, fase 1). |

## 2026-11-24 — Prueba de campo y gemelo digital (fases 5, 6 y 7), `estructura1`

| Archivo | Qué muestra |
|---|---|
| `00_componentes_migracion_esp32.jpeg` | Componentes para la migración futura: ESP32-C3 Super Mini, RTC DS3231 (ZS-042) y adaptador microSD. |
| `01_docker_odm_corriendo.png` | Docker Desktop con OpenDroneMap procesando las 94 fotos (8 núcleos). |
| `02_verificacion_caja_negra.txt` | Sesión 27: 1891 filas, 0 errores; línea de tiempo; precisión estática del GPS (50 % ≤ 2.2 m, 95 % ≤ 5.0 m); 5 paradas detectadas. |
| `03_revision_fotos.txt` | 94 fotos con GPS; dos vueltas completas; todas con la cámara a 0°. |
| `04_muestra_fotos_vuelta_alta.jpg`, `05_muestra_fotos_vuelta_baja.jpg` | Muestras de cada vuelta del dron. |
| `06_fotos_consecutivas_traslape.jpg` | Fotos consecutivas: traslape entre una y la siguiente. |
| `07_odm_vista_superior_camaras.png` | Vista superior de OpenSfM: posiciones de cámara alrededor del edificio. |
| `08_odm_grafo_coincidencias.png` | Grafo de coincidencias entre fotos. |
| `09_odm_estadisticas.json` | Estadísticas de OpenSfM: 76/94 fotos alineadas, reproyección 0.96 px. |
| `10_odm_corrida1_error_memoria.txt` | Problema: la 1.ª corrida se quedó sin memoria (puntos del horizonte). Solución: `--auto-boundary`. |
| `11_mapa_temperatura_satelite.png` | Recorrido de la caja negra sobre el satélite, coloreado por temperatura: los lados O y S más calientes (sol de la tarde). |
| `12_odm_reporte_calidad.pdf` | Reporte de calidad que genera OpenDroneMap. |
| `13_odm_corrida2_log_completo.txt` | Registro completo de la 2.ª corrida (exitosa). |
| `14_gemelo_salida_consola.txt` | Salida de los módulos del gemelo (fusión, humectación, espesores, volumen, mapa, visor). |
| `15_ortomosaico.png`, `16_modelo_elevacion_dsm.png` | Ortomosaico y DSM: deformados porque no hubo fotos hacia abajo (lección para la próxima captura). |
| `17_mapa_gemelo_satelite_espesores.png` | Mapa del gemelo: satélite, temperatura y puntos de espesor sintéticos (VR). |
| `18_visor3d_gemelo.png` | Visor 3D con la nube de puntos recortada. |
| `19_visor3d_malla_textura_v1.png` | Visor 3D con la malla texturizada de ODM (solo dos esquinas bien reconstruidas). |
| `20_visor3d_volumen_lod1_malla.png` | Visor 3D con el volumen simplificado (LOD1, 39.5 × 35.0 × 7.9 m), la malla y los datos. |
| `21_mapa_planta_lod1.png` | Planta LOD1 sobre el satélite (aproximada, ±5 m). |
| `22_volumen_lod1.json` | Medidas del volumen LOD1 y método (con la 1.ª corrida). |
| `23_odm_v2_reporte_calidad.pdf` | Reporte de calidad del reproceso v2 (ajustes para fachadas). |
| `24_odm_v2_estadisticas.json` | Estadísticas v2: 86/94 fotos alineadas, reproyección 0.84 px. |
| `25_odm_v2_vista_superior_camaras.png` | Vista superior de cámaras del reproceso v2. |
| `26_odm_v2_log_completo.txt` | Registro completo del reproceso v2. |
| `27_gemelo_v2_salida_consola.txt` | Salida del gemelo con la v2 (volumen LOD1: 37.5 × 30.0 × 5.8 m). |
| `28_visor3d_v2_malla_lod1.png` | Visor 3D con la v2: malla de 433 mil caras (tres esquinas y muros O, N y S), volumen LOD1 y datos. |
| `29_mapa_v2_planta_lod1.png` | Planta LOD1 de la v2 sobre el satélite: coincide con la azotea. |
| `30_esp32_m1_firmware_micropython.txt` | Migración, etapa M1: chip ESP32-C3 identificado, MicroPython 1.29.0 cargado, prueba del LED. |
| `31_esp32_m2_microsd.txt` | M2: microSD en el ESP32; 200 filas con `flush` + `sync` en 33.5 ms de media. |
| `32_esp32_m2_gps.txt` | M2: GPS en el ESP32, 82 frases NMEA válidas en 15 s; reloj y DHT22 sin 3.3 V. |
| `33_esp32_m2_sd_gps_dht.txt` | M2: microSD y GPS funcionando; DHT22 sin alimentación. |

## 2026-11-25 — Migración a ESP32-C3: programa completo (etapa M3)

| Archivo | Qué muestra |
|---|---|
| `02_esp32_m3_programa_completo.txt` | 153 pruebas en la PC; 60 filas en 59.2 s en el ESP32; RAM libre 142 KB; CSV del ESP32 verificado con 0 errores. |
| `sesiones_esp32/sesion_1001.csv`, `.json` | Primera sesión grabada por el ESP32 (bajo techo, sin DHT22 ni DS3231) y sus metadatos. |

## 2026-11-26 — ESP32-C3 con los cuatro módulos (placa de expansión)

| Archivo | Qué muestra |
|---|---|
| `01_esp32_m2_cuatro_modulos.txt` | Diagnóstico con DS3231, DHT22, GPS y microSD funcionando; ajuste del reloj; sesión 1003 (60 filas, 0 fallas del DHT22) y verificador con 0 errores. |
| `sesiones_esp32/sesion_1003.csv`, `.json` | Primera sesión del ESP32 con los cuatro módulos (bajo techo, sin fix, hora del DS3231). |

## 2026-11-30 — Migración a ESP32-C3: placa soldada (M2, M3) y pruebas de mesa (M4)

| Archivo | Qué muestra |
|---|---|
| `01_esp32_m2_m3_todos_los_modulos.txt` | Los cuatro módulos respondiendo con la placa soldada; DS3231 ajustado; sesión 1004 (60 filas) verificada con 0 errores. |
| `02_esp32_m4_pruebas_de_mesa.txt` | M4: verificador y análisis de las sesiones 1005 a 1010 (73.2 min continuos, 5 cortes de energía, cierre con BOOT; 4689 filas, 0 errores). |
| `sesiones_esp32/sesion_1004.csv`, `.json` | Sesión de prueba de 60 filas antes de M4 (la 1003 está en `2026-11-26/`). |
| `sesiones_esp32/sesion_1005` | Grabación continua de 4394 filas (13:04–14:17 h, hora local). |
| `sesiones_esp32/sesion_1006` a `sesion_1009` | Sesiones interrumpidas por los cortes de energía provocados (metadatos sin cerrar, como se espera). |
| `sesiones_esp32/sesion_1010` | Sesión cerrada con el botón BOOT (metadatos con hora de cierre). |
| `sesiones_esp32/estado.json` | Contador de sesiones de la microSD (`ultima_sesion = 1010`). |
| `03_estructura2_fotos_dron.jpg` | Miniaturas de las 21 fotos del tanque elevado del ITSUR (`estructura2`, DJI_0351–0371, 2026-11-30) usadas en ODM; se excluyeron 6 fotos de personas (DJI_0372–0377). |
| `04_estructura2_nube_vistas.png` | Nube densa de ODM vista desde los cuatro lados y en planta: tanque de ~3.8 × 3.5 m y ~3 m de alto, a 14.7–17.8 m sobre el despegue, con las dos columnas visibles hasta ~11 m. |
| `05_estructura2_visor3d.png` | Visor 3D (`gemelo/salidas/estructura2/modelo3d.html`) con la malla texturizada, sin datos de la caja negra. |

## 2026-12-02 — ESP32-C3: reconexión tras dos días apagada, prueba de campo (M5) y gemelo del tanque

| Archivo | Qué muestra |
|---|---|
| `errores_esp32_flash.txt` | Error que anotó la caja: la microSD dejó de responder al escribir (sesión 1011, 27 filas) y la placa se reinició sola. En esa sesión el DS3231 había perdido la hora (OSF) y las filas llevan `HORA_NO_SINC`. |
| `02_m5_campo_y_gemelo_estructura2.txt` | Verificador de las sesiones 1011–1014 (1909 filas, 0 errores) y salida del gemelo de `estructura2` con la sesión 1014: fusión, humectación, suelo fijo y espesores; resumen de la sesión (fix a los 39 s, salto de 2 s de la hora GPS en la fila 105). |
| `03_estructura2_mapa_sesion_1014.png` | Mapa web del gemelo del tanque elevado: lecturas de temperatura de la sesión 1014 y puntos de espesor sintéticos sobre el satélite. |
| `04_estructura2_visor3d_gemelo.png` | Visor 3D del gemelo del tanque elevado: malla texturizada de ODM, lecturas a 1.2 m del suelo y espesores sintéticos. |
| `sesiones_esp32/` | CSV y JSON de las sesiones 1011 (microSD trabada), 1012 (reloj sin hora), 1013 (bajo techo, 26 min sin fix) y 1014 (campo), y `estado.json` (`ultima_sesion = 1014`). |
