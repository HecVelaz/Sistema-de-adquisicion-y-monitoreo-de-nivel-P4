# Pendientes

Tareas y próximos pasos, por prioridad. Lo terminado se borra de aquí y queda en `docs/BITACORA.md`.

El plan `documentos/Reportes/P4_Final/Pendientes_hasta_14_12.pdf` quedó viejo: la presentación es el **23/12/2026**.

## Para la presentación (23/12)

1. **Resultados a presentar**: solo los de la tabla de `docs/ESTADO.md`. Los ensayos del 7–10/12 no se hicieron: van como pendientes o trabajo futuro. Si queda tiempo antes, el más valioso es la **exactitud** contra cinta métrica (punto 8).
2. **Diapositivas** (~16) según `documentos/Reportes/P4_Final/Estructura_presentacion_final.md`, y subirlas a esa carpeta.
3. **Informe final**: partir de `P4_2doParcial/latex_informe_2P/`; actualizar resultados, conclusiones, resumen y cronograma real.
4. **Demo**: decidir si es en vivo. Si lo es, encender la estación con tiempo, comprobar que el radar responde y que la página pasa a EN LÍNEA. Tener un video o capturas de respaldo.
5. Copiar `datos.csv` de la microSD antes de volver a usarla: da la disponibilidad real y el fin de la prueba con UPS.
6. Anotar por qué terminó la prueba con UPS el 6/12 06:44 (batería o apagado), qué cargas tenía y el estado inicial de las baterías.
7. Ensayo de cronometrado de la presentación y repaso de las preguntas probables.

## Ensayos no realizados

Procedimientos: `documentos/Reportes/P4_2doParcial/Plan_de_ensayos.md`; velocidad, anexo A de la estructura de la presentación.

8. **Exactitud sobre agua**: 4 alturas × 10 lecturas contra cinta (≤ ±10 mm), nivelado, anotar roll/pitch (`0x0009`/`0x000A`). Señal: probar potencia de nivel 7 → 3 → 0.
9. **Respaldo por módem**: con WiFi apagado (o `-DSOLO_MODEM=1`), ver `OK` del PHP por GPRS y que no haya duplicados al volver el WiFi.
10. **Cortes**: 9 de red más y 10 de energía (incluso durante la escritura en la SD).
11. **Consumo** del ESP32 y del módem.
12. **Velocidad**: flotador entre dos marcas alrededor de 0,7·H, ≥ 10 pasadas, lectura cada 0,2 s. Antes, agregar a `leer_radar_pc.py` la velocidad superficial `0x000F` (float LE).
13. Si el error con agua es constante, corregir la calibración (hoy −46 mm, registro `0x07D8`) y anotar ambos valores. Definir un umbral de señal mínima.
14. Averiguar qué pasó el 27/11 de 15:05 a 21:35 (distancia ~1,04 m).
15. Conciliar microSD ↔ BD ↔ página y definir `ALARMA_DISTANCIA_M` en `web/index.html`.

## Si sobra tiempo

16. Regenerar desde KiCad el esquemático PDF de `planos/` y el BOM `.csv`; `ERC.rpt` (faltan PWR_FLAG) y `DRC.rpt` viejo.
17. Disponibilidad de la línea de base de P3 (9 meses) por SQL: esperados vs recibidos por mes, cantidad y duración de huecos.
18. `sdkconfig` declara flash de 2 MB y el módulo tiene más; `Firmware_Pruebas/sdkconfig.defaults` habla de N8R8.
19. Verificar la pila BT1 (CR2032) del DS3231.
20. Revisar si el README raíz describe bien `components/` (en `Firmware_Pruebas` se llaman `led_blink`, `dtu`, `rtc`, `sensor`).

## Después de la presentación

21. **Renovar el token de GitHub antes del 2027-01-19** (nuevo token en `credenciales.h` + recargar la placa).
22. Preguntar quién lee la tabla de la estación (¿la predicción?) y decidir si se borran los datos que no son del arroyo o si las pruebas van a una tabla aparte.
23. Pedir al administrador del servidor un script nuevo para la trama `d=<epoch>,<id>,<distancia>,<velocidad>,<estado>` (sin tocar el actual) y sugerirle mejoras de seguridad.
24. Pedir al vendedor la hoja de datos de la versión exacta (serie y firmware V25). Leer `0xEA60–63` desde la placa.
25. Si la red bloquea NTP: tomar la hora del encabezado `Date` de la respuesta del servidor.
