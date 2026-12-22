# Estado del proyecto — 2026-12-22

Foto del estado actual. Se reescribe al cerrar cada sesión (`/cerrar`); la historia está en `docs/BITACORA.md`.

## Contexto

- P3 terminado (línea de base). P4: 1.er parcial 46/50; 2.º parcial entregado; promedio de proceso 74 % → derecho a final.
- **Presentación final: miércoles 23/12/2026.** Las fechas "14/12" de documentos anteriores son el plan viejo.
- **Los ensayos previstos para el 7–10/12 no se hicieron** (confirmado por el equipo el 22/12). En el repo tampoco están el informe final ni las diapositivas.

## Por dónde empezar

| Para… | Leer |
| --- | --- |
| Entender el sistema | `README.md` |
| Preparar la presentación | `documentos/Reportes/P4_Final/Estructura_presentacion_final.md` |
| Texto y figuras para reutilizar | `documentos/Reportes/P4_2doParcial/Informe_2doParcial_P4.pdf` (fuente `latex_informe_2P/`) |
| Armar y cablear | `documentos/Reportes/P4_2doParcial/Guia_conexion_radar_FM02B.pdf` |
| Procedimiento de los ensayos | `documentos/Reportes/P4_2doParcial/Plan_de_ensayos.md` |
| Alcance y porqués | `docs/DECISIONES.md` |
| Datos medidos | `documentos/Evidencias_Pruebas/datos/lecturas_pagina_20nov_06dic.csv` |

## Resultados de los ensayos

| Ensayo | Umbral | Resultado registrado | Situación |
| --- | --- | --- | --- |
| Disponibilidad 7 días (20/11 22:00 → 27/11 22:00) | ≥ 95 % | **98,0 %** (1975 de 2016), 0 duplicados | Cumple según la página; falta cruzar con SD y BD |
| Autonomía con UPS (5/12 14:34 → 6/12 06:44) | — | **≥ 16 h 10 min**, 486 de 486 lecturas (cada 2 min) | Falta saber si terminó por batería y qué cargas tenía |
| Repetibilidad, blanco quieto (449 lecturas) | — | Media 0,943 m, desviación 2,1 mm | No reemplaza la exactitud |
| Exactitud sobre agua | ≤ ±10 mm | 1 altura en seco | **No se hizo** (4 alturas × 10 lecturas) |
| Cortes de red | ≥ 10, 0 perdidos / 0 duplicados | 1 corte, 0 / 0 | **No se completó** (faltan ≥ 9) |
| Cortes de energía | ≥ 10, 0 perdidos / 0 duplicados | — | **No se hizo** |
| Respaldo por módem (con el firmware del 5/12) | — | — | **Sin probar** |
| Consumo | — | Radar 126 mA a 12 V (~1,5 W) | Faltan ESP32 y módem |
| Velocidad | ≤ 0,05 m/s o ≤ 10 % | — | **No se hizo** |

En la presentación, lo no hecho va como pendiente o trabajo futuro, sin números.

## Estación

- **Apagada a propósito** desde después del 6/12 06:44 (último dato, id 3946). La página muestra CAÍDA: es lo esperado.
- **Para encenderla** (demo): 12 V en J2 (radar), 12 V aparte al módem, 5 V en J9 o J4 (nunca los dos). Con WiFi, la primera lectura sale en el siguiente minuto par. Si no arranca, botón RESET.
- Firmware cargado: el del 5/12, WiFi primero + módem de respaldo, **medición cada 2 min** (el código por defecto compila con 5 min).
- Al arrancar el 5/12 el radar no respondió en los primeros intentos y después midió normal; no se registró la causa. Probarlo con tiempo.
- Huecos conocidos en la página: 1/12 12:55–20:55, 1/12 22:05 – 2/12 12:13, 2/12 12:20–15:54 y 2/12 17:02 – 5/12 14:22. Distancia anómala: 27/11 15:05–21:35 (~1,04 m), sin explicación registrada.

## Radar FM02B

- Firmware en J3 (115200, dirección 1). `0x0001` = distancia en mm; velocidad `0x01F4` (filtrada, × 0,001 m/s).
- Señal 15–23 dB (el manual pide > 30). Velocidad: con el blanco quieto da picos de ±0,15–0,27 m/s.
- Configuración (Bluetooth): calibración −46 mm, potencia de nivel 7 (mínima), sensibilidad 5. Sin modo de reposo.
- No hay datasheet oficial de la versión exacta; los tres PDFs de `P4_2doParcial/` son la referencia.

## Placa V3

- Conectores: **J2** jack 12 V · **J9** USB-C o **J4** jack 5 V (ESP32) · **J3** radar (1 +12 V, 2 A, 3 B, 4 GND) · **J8** módem DTU (A/B).
- Tras cargar firmware o abrir el puerto serie a veces queda en modo descarga: **RESET** o `esptool --after watchdog_reset` (bitácora del 5/12).
- Esquemático PDF de `planos/` y BOM `.csv` **desactualizados**; valen el `.kicad_pcb` y los `.kicad_sch`. Pila BT1 del DS3231 sin verificar.

## Comunicación, página y base de datos

- PHP (`d=<epoch>,<distancia>`) por WiFi → módem → cola en la SD. PC (UDP) y página (HTTPS) por WiFi. Todo queda en `datos.csv` de la SD.
- Credenciales, URL, IP de la PC y token: solo en `credenciales.h`, que **no está en el repo**; pedirlo al equipo para compilar (plantilla `credenciales_ejemplo.h`).
- Página: https://hecvelaz.github.io/Sistema-de-adquisicion-y-monitoreo-de-nivel-P4/ (30 días). **El token de GitHub vence el 2027-01-19.**
- BD: columna generada `estado` y vista `Masi_estado_estacion`. La tabla tiene **datos de banco que no son del arroyo** (desde el 19/11).
