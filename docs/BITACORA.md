# Bitácora

Registro por fecha de lo hecho en cada sesión. El estado actual está en `docs/ESTADO.md`; lo que falta, en `docs/PENDIENTES.md`.

## 2026-12-22 — Repositorio al día para la presentación final (23/12)

### Hecho

- **La presentación final es el 23/12/2026** (antes figuraba el 14/12). Se actualizaron README, `ESTADO.md`, `PENDIENTES.md`, `REVISION.md` y la estructura de la presentación para que un compañero pueda usar el repo como base.
- **La estación está apagada a propósito** (confirmado por el usuario): que la página muestre CAÍDA es lo esperado.
- **Prueba de autonomía de la UPS**: el último dato en la página es del **6/12 06:44** (id 3946). Desde el 5/12 14:34 son **16 h 10 min y 486 de 486 lecturas**, sin huecos. No está registrado si terminó por batería agotada o porque se apagó: se informa como **≥ 16 h 10 min**.
- En esa prueba, con el blanco quieto (5/12 15:48 → 6/12 06:44, 449 lecturas): distancia 0,940–0,947 m, media 0,943 m, desviación 2,1 mm; señal mediana 18 dB. Es repetibilidad, **no** exactitud (sin referencia de cinta).
- Velocidad: picos de ±0,15–0,27 m/s con el blanco quieto hasta las 20:22 del 5/12; después, 0,000 hasta el final.
- **Copia de los datos de la página** en `documentos/Evidencias_Pruebas/datos/lecturas_pagina_20nov_06dic.csv` (3637 lecturas, 0 duplicados): la rama `datos` borra lo que tiene más de 30 días en cuanto llega una lectura nueva.

### Observaciones

- **Los ensayos previstos del 7/12 al 10/12 no se hicieron** (confirmado por el usuario). Tampoco hay informe final ni diapositivas en el repo.
- El firmware compila (`pio run`, sin cargar). No se probó nada en la placa.

## 2026-12-05 — Firmware WiFi primero + módem de respaldo, cada 2 min

### Hecho

- Se cargó en la placa (por USB, `/dev/ttyACM*`) el cambio de `main.c` que estaba sin commitear: **PHP por WiFi primero y, si falla, por el módem GPRS** (`envio_php`), con la opción `-DSOLO_MODEM=1` para probar solo el módem. `Software/CLAUDE.md` describe el flujo nuevo.
- Intervalo: primero 1 min, después **2 min** (el usuario lo pidió para perder menos datos en los reinicios). Una carga intermedia con 3 min se cortó; probablemente quedó grabada y corrió algunos ciclos (los id saltaron de 3454 a 3459).
- Comprobado por el puerto serie: conecta a "FIUNA" (RSSI −56/−60 dBm), sincroniza el RTC por NTP y se alinea con los slots. Slot 14:30:00 (id 3459): SD ✓, PC ✓, **PHP HTTP 200 OK por WiFi**, página ✓.
- **El radar no respondió** en ningún intento ("Sin respuesta del radar (reg 0x0001)") → se envió `-1`. Hay que revisar los 12 V y el RS485 (J3).
- El módem no se probó: con WiFi presente no se usa el respaldo.
- Confirmado en la base de datos del servidor: llegan filas cada 2 min (al principio se miró por error otra base, que mostraba cada 5 min).

### Prueba de autonomía de la UPS (resultado en la entrada del 22/12)

- **Inicio: 5/12 14:34** (id 3461), estación alimentada solo por la UPS, medición cada 2 min. Fin = hora del último dato (±2 min); confirmar con la SD.
- Seguimiento por la página (`datos.json`) cada 30 min:

| Hora | id | Tiempo con UPS | Lecturas desde 14:34 | Distancia / señal |
| --- | --- | --- | --- | --- |
| 15:18 | 3483 | 44 min | 23 de 23 | 0,394 m / 4 dB |
| 15:48 | 3498 | 74 min | 38 de 38 | 0,945 m / 19 dB |
| 16:18 | 3513 | 104 min | 53 de 53 | 0,946 m / 19 dB |
| 16:48 | 3528 | 134 min | 68 de 68 | 0,946 m / 18 dB |
| 17:18 | 3543 | 164 min | 83 de 83 | 0,946 m / 18 dB |
| 17:48 | 3558 | 194 min | 98 de 98 | 0,947 m / 18 dB |
| 18:18 | 3573 | 224 min | 113 de 113 | 0,947 m / 18 dB |
| 18:48 | 3588 | 254 min | 128 de 128 | 0,947 m / 18 dB |
| 19:18 | 3603 | 284 min | 143 de 143 | 0,947 m / 18 dB |
| 19:48 | 3618 | 314 min | 158 de 158 | 0,947 m / 18 dB |

- Al empezar, el radar medía **0,393 m con 3–4 dB** (apuntaba a algo cercano, no al blanco). Entre 15:36 y 15:48 se reacomodó: desde ahí **0,945 m y 19 dB**. El consumo pudo variar un poco en ese cambio.
- Falta anotar qué cargas estaban en la UPS (radar, módem, ESP32) y el estado de las baterías al empezar.

### Datos de la página revisados

- **Sin datos del 2/12 17:02 al 5/12 14:22** (~3 días): ver en la SD si la estación siguió midiendo.
- 1/12 21:10 – 2/12 12:20: distancia 0,197 m con 4–11 dB (el radar apuntaba a otra cosa).
- Velocidad: picos de ±0,16 m/s con el blanco quieto (ruido ya conocido).

### Observaciones

- Al abrir el puerto serie con pyserial (DTR/RTS) la placa quedó en **modo descarga** ("waiting for download"). Sale con `esptool --after watchdog_reset`; después el puerto cambia de número (`ttyACM0` ↔ `ttyACM1`). Para leer el log sin reiniciarla: abrir con DTR y RTS en falso antes de `open()`.
- En la sesión se respondió en inglés por error; el idioma del proyecto es español.

### Comandos útiles

```bash
cd Software/Firmware_Final
PLATFORMIO_BUILD_FLAGS=-DINTERVALO_MEDICION_MIN=2 pio run -t upload --upload-port /dev/ttyACM0
# Si quedó en modo descarga
python ~/.platformio/packages/tool-esptoolpy/esptool.py --chip esp32s3 --port /dev/ttyACM0 --after watchdog_reset read_mac
```

### Commits

- Ver el commit de cierre de esta fecha (firmware + notas).

## 2026-12-01 — Repo compartido con un amigo para revisión externa

### Hecho

- Se subieron los dos PDFs del informe del 2.º parcial que estaban sin commitear: `Informe_2doParcial_P4.pdf` (actualizado) y `Aguilar_Tullo_Velazquez_P4_23_11_26.pdf` (versión entregada el 23/11). Antes se buscó en su texto (`pdftotext`) las cadenas de `credenciales.h`, IPs, tokens y teléfonos: nada.
- **`docs/REVISION.md` reescrito** para cualquier revisor (Codex, Claude, Cursor o una persona), no solo para Codex. Contexto al día: radar FM02B ya integrado (115200, `0x0001`/`0x01F4`), Store and Forward GPRS → WiFi → SD, PC y página, 7 días al 98 %, ensayos del 7–10/12 y final del 14/12. Aclara que falta `credenciales.h` a propósito y que el PDF del esquemático y la BOM están desactualizados. Pide terminar con 5 prioridades antes de la final.
- Para compartir: el enlace del repo (público) y, al revisor, "seguí `docs/REVISION.md`".

### Observaciones

- El control de credenciales del diff de `REVISION.md` coincidió con "FIUNA": es el nombre de una red WiFi de `credenciales.h`, pero aquí es el nombre de la facultad (ya estaba en 13 archivos). No hubo filtración. Conviene revisar el diff **antes** de encadenar commit y push.

### Commits

- `bf47f35` Informe 2P: PDF actualizado y versión entregada del 23/11
- `e525a93` REVISION.md: contexto actualizado para revisores externos

## 2026-11-28 — Nota del 2.º parcial, plan hasta la final y datos de la estación

### Hecho

- **Promedio de proceso: 74 %** (todo de PRY, peso 100 %; mínimo 60 %) → **derecho a final**. Presentación final y entrega del informe final: **lunes 14/12/2026**. La captura de la nota (`P4_2doParcial/prom.png`, con nombre y cédula) se agregó al `.gitignore`.
- **Estructura de la presentación final**: `documentos/Reportes/P4_Final/Estructura_presentacion_final.md` (~16 diapositivas, 15–20 min, reparto, preguntas probables). Anexo A: **ensayo de velocidad** (objeto o flotador entre dos marcas vs. radar).
- **Lista de pendientes en PDF**: `documentos/Reportes/P4_Final/Pendientes_hasta_14_12.pdf` (fuente `latex_pendientes_final/main.tex`). Del 30/11 al 4/12 está la entrega del robot de Robótica 1 y 2: **ensayos del 7/12 al 10/12**, informe y presentación del 11/12 al 13/12.
- **Datos de la estación leídos desde casa** (copia de la página, rama `datos`, `datos.json`; la placa está en la FIUNA y no hay forma remota de leer la microSD):
  - 2176 lecturas del 20/11 19:40 (id 228) al 28/11 12:50 (id 2434). Sin dato del radar: 22, todas del 20/11 19:40–21:50 (radar desconectado). Desde el 20/11 22:00, todas válidas.
  - **Prueba de 7 días (20/11 22:00 → 27/11 22:00): 1975 de 2016 = 98,0 %** (umbral 95 %). Es una cota inferior: la página no recibe lo que falló al enviarse; la disponibilidad real sale de la microSD y la BD.
  - 24 huecos de 10–60 min en la página (el mayor, 21/11 17:55–18:55); 31 ids que no llegaron a la página, 0 duplicados.
  - Distancia: mediana 0,876 m (0,871–0,881). **El 27/11 de 15:05 a 21:35 saltó a ~1,04 m** y volvió: falta saber si alguien movió el balde o el radar.
  - Señal 15–23 dB (mediana 19), por debajo de 30 dB. Velocidad 0,000 salvo 32 picos aislados de ±0,16–0,22 m/s.

### Ensayo de velocidad (idea del equipo, a hacer el 9/12)

- El haz de velocidad sale a ~55° de la horizontal y toca el agua a ≈ 0,7·H delante del radar: las marcas van alrededor de ese punto y el objeto se mueve en la dirección del haz.
- Leer desde la PC cada 0,2 s (`leer_radar_pc.py --intervalo 0.2`); `0x01F4` está filtrado, conviene sumar `0x000F` (velocidad superficial, float LE).
- Flotador casi sumergido, ≥ 10 pasadas, video a 60 fps. Criterio propuesto: ≤ 0,05 m/s o ≤ 10 %. Rango del radar 0,05–20 m/s, ±0,01 m/s.

### Observaciones

- Las sesiones del 23/11 (commits `07f56d4` a `d2ff0f9`, informe del 2.º parcial) no tienen entrada en la bitácora.
- Sin commitear y fuera de este commit: `Informe_2doParcial_P4.pdf` modificado y `Aguilar_Tullo_Velazquez_P4_23_11_26.pdf` (no son de esta sesión).

### Comandos útiles

```bash
# Leer los datos que la placa sube a la página (sin tocar la estación)
gh api "repos/HecVelaz/Sistema-de-adquisicion-y-monitoreo-de-nivel-P4/contents/datos.json?ref=datos" \
   -H "Accept: application/vnd.github.raw" > datos.json
# Recompilar la lista de pendientes (desde P4_Final/latex_pendientes_final/)
pdflatex -output-directory=/tmp main.tex && pdflatex -output-directory=/tmp main.tex && cp /tmp/main.pdf ../Pendientes_hasta_14_12.pdf
```

## 2026-11-21 — Verificación del repo, informe del 2.º parcial subido y CLAUDE.md de Software adelgazado

### Hecho

- **`/verificar`**: `AGENTS.md` como symlink OK, rutas citadas OK, `ESTADO.md` < 80 líneas, `pio run` sin warnings en `Firmware_Final` (Flash 72,3 %) y `Firmware_Pruebas` (build incremental: no recompiló nada). Fallaban `Software/CLAUDE.md` (9099 bytes y estado con fechas) y 8 archivos versionados > 5 MB de antes (zip de Espressif, STEP, SolidWorks, PDFs de P3/P4).
- **`Software/Moden/Gm3Cfg.ini` guarda la IP del servidor** (`HTPSV=`) y no estaba ignorado: `Software/Moden/` y `Software/Moden.rar` al `.gitignore`. Los manuales que ya estaban versionados siguen versionados.
- **La captura de Grafana del informe mostraba la IP del servidor** en la barra del navegador: se recortó la barra (`figuras/grafana.png`, 1911×960 → 1911×912), se recompiló el informe (32 págs.), se copió a `Informe_2doParcial_P4.pdf` y se actualizó el zip de Overleaf. Antes del commit se buscaron en lo que se subía la IP y los valores de `credenciales.h`: nada. La captura original quedó fuera del repo.
- Subidos: informe del 2.º parcial (fuente LaTeX, PDF 5,5 MB y zip 7,1 MB; > 5 MB, como los del 1.er parcial), 14 fotos de la bancada, `leer_radar_pc.py` (radar directo a la PC con adaptador USB–RS485, mismo formato que `lecturas_pc.csv`) y el plan de ensayos con esa alternativa.
- **`/adelgazar-claude`** sobre `Software/CLAUDE.md` (9099 → 7985 bytes): estado con fecha → `ESTADO.md`; motivos (RTC en el año 2000, stack 3584 → 8192) → `DECISIONES.md`; README/`components/` → `PENDIENTES.md`; parámetros AT y modo comando del módem → `Software/Moden/Moden.md`; se quitó lo repetido con la raíz y las notas. El `CLAUDE.md` raíz no cambió. Rama `adelgazar-claude` mergeada (fast-forward) y borrada.

### Observaciones

- Si el PDF entregado el 16/11 llevaba la captura completa, ese PDF muestra la IP; en el repo no está.
- Los SSID de las redes WiFi siguen escritos en `ESTADO.md` y `DECISIONES.md` (la regla dice que van solo en `credenciales.h`).

### Comandos útiles

```bash
# Recompilar el informe del 2.º parcial y actualizar PDF y zip (desde P4_2doParcial/)
cd latex_informe_2P && pdflatex main.tex && pdflatex main.tex && cp main.pdf ../Informe_2doParcial_P4.pdf
zip ../latex_informe_2P_overleaf.zip figuras/<archivo cambiado>   # actualiza solo ese archivo
# Buscar texto en lo que se va a commitear
git grep --cached -l -a '<texto>' -- $(git diff --cached --name-only)
```

### Commits

- `8e5400f` Informe del 2.º parcial, fotos del banco y lector del radar por USB-RS485 (push)
- `27f7882` Adelgazar Software/CLAUDE.md (9099 → 7985 bytes) (push)

## 2026-11-20 (tarde) — Envío a la PC, página en GitHub Pages, FIUNA y módem GPRS

### Hecho

- **Lectura completa a la PC por UDP** (`wifi_send_pc`): en cada medición la placa manda la línea de `datos.csv` (`epoch,id,distancia_m,velocidad_ms,senal_db,estado`) a `PC_IP:5005`. Receptor `Software/receptor_pc/receptor_udp.py` → `lecturas_pc.csv` (en `.gitignore`). El modo banco también manda a la PC cada 2 s. La velocidad **no** va al PHP. En la PC hubo que abrir el firewall: `sudo ufw allow 5005/udp`.
- **Lista de redes WiFi** (`WIFI_REDES` en `credenciales.h`): FIUNA primero, `LabEquiposMedicos` de respaldo. Se usa la primera que aparece en el escaneo; tras 3 desconexiones pasa a la siguiente. Con FIUNA conectó (RSSI −50 a −62 dBm).
- **Broadcast**: `PC_IP "255.255.255.255"`; probado en FIUNA: llega a la PC sin importar su IP (FIUNA no aísla clientes).
- **Página de monitoreo en GitHub Pages** (https://hecvelaz.github.io/Sistema-de-adquisicion-y-monitoreo-de-nivel-P4/): la placa hace `repository_dispatch` (evento `lectura`) por HTTPS después del PHP; el Action `lectura.yml` valida la línea y la agrega a `datos.json` en la rama `datos` (un commit reescrito con `--force`, últimos 30 días); `pagina.yml` publica `web/`. La página muestra distancia, velocidad, señal, antigüedad, estado (EN LÍNEA / CAÍDA > 15 min), alarma, gráficos 24 h / 7 d / 30 d y últimas lecturas; lee `datos.json` por la API de GitHub (o raw). Token *fine-grained* solo para este repo, **Contents: Read and write**, vence **2027-01-19**; está solo en `credenciales.h`. La primera vez dio HTTP 403 (faltaba el permiso Contents): se corrigió editando el token, sin recargar la placa.
- Se descartó la versión anterior de la web (BD → GitHub Actions cada 15 min), porque la velocidad no está en la BD. No se subió.
- **Módem USR-GPRS232-730** (firmware V3.2.2) configurado por AT desde la PC (adaptador CH340, `/dev/ttyUSB0`, 115200): ya estaba en `HTTPD`, POST, servidor y header correctos, timeout 10 s, filtro de cabeceras `on`, APN `internet.tigo.py`. Solo se cambió la URL de `/level/insertarFecha.php` a `/level/insertarMasi.php` y se guardó con `AT+S`. Señal 25–27/31. **Trama de prueba desde la PC: `d=1795218343,-1.000` → `OK`** (queda en la BD una fila `-1` del 20/11 a las 20:45:43).
- **Firmware: PHP por el módem con respaldo WiFi** (`envio_php`): módem primero; si no hay `OK`, WiFi; si fallan los dos, cola en la SD. La tarea de pendientes ya no exige WiFi. `dtu_send_level` lee hasta `OK`, 500 ms de silencio o 15 s (antes esperaba siempre 12 s). Probado en la placa a las 21:05 (id 241): SD + PC + **`Respuesta DTU: OK` en 3,9 s** + página.
- El módem no puede enviar a GitHub: solo HTTP (GitHub exige HTTPS) y un único servidor.

### Problemas y lecciones

- Abrir el puerto USB-JTAG con pyserial reinició la placa varias veces. Una vez cortó el envío de la medición de las 21:00 (id 240): llegó a la PC y a la BD (el POST del módem ya había salido), pero no a la página. Otra vez la dejó en modo descarga y no salió con esptool: hizo falta el **botón RESET**.
- Mediciones que no existen por cambios de firmware: 18:45 y 18:50 (modo banco) y 20:40–20:55 (placa desconectada para configurar el módem). La 18:40 (id 218) fue a la IP vieja de la PC.
- El radar estuvo desconectado toda la tarde: todas las lecturas son `-1` / estado 1 (SIN RESPUESTA) en la BD, la PC y la página.

### Comandos útiles

```bash
python3 Software/receptor_pc/receptor_udp.py            # desde la raíz del repo; guarda lecturas_pc.csv
gh run list -R HecVelaz/Sistema-de-adquisicion-y-monitoreo-de-nivel-P4 -w "Lectura de la estacion" -L 3
gh api "repos/HecVelaz/Sistema-de-adquisicion-y-monitoreo-de-nivel-P4/contents/datos.json?ref=datos" -H "Accept: application/vnd.github.raw+json"
# Módem en modo comando (115200): "+++" → "a" → enviar "a" → "+ok"; AT+HTPURL, AT+HTPSV, ...; AT+S guarda y reinicia
```

- **Documentación** (después del cierre): `README.md` reescrito para P4; guía del radar al día (módem en J8, envíos, `credenciales.h` nuevo, registros `0x07D7`/`0x07D8`/`0x07D9`/`0xEA60` con tramas y CRC verificados, sin reposo, filtro de 128 muestras, fallas del módem y de GitHub) y su PDF regenerado (9 págs.); **plan de ensayos** `P4_2doParcial/Plan_de_ensayos.md`. Manuales y programa del módem subidos (`8d829f5`, `ac7e566`); `Gm3Cfg.ini` no (tiene la IP del servidor).

### Commits

- `fe41809` Envío de la lectura completa a la PC por UDP y lista de redes WiFi
- `17a61b1` Página de monitoreo en GitHub Pages con nivel y velocidad (+ rama `datos` creada y Pages activado con origen GitHub Actions)
- `938929f` PHP por el módem GPRS con respaldo WiFi; PC y página por WiFi

## 2026-11-19/20 — Radar en la placa, corte de red, estado en la BD y firmware con id

### Hecho

- **Radar conectado a J3 y probado con el firmware**: respondió a la primera (115200, dirección 1, sin invertir A/B, sin errores de CRC). Registro `0x0001` confirmado como distancia: **0,197 m del radar contra ~19,7 cm con cinta** (una sola altura, sobre una superficie; falta el agua). Señal 15–18 dB apuntando a superficies (< 30). Velocidad (`0x01F4`) = 0,000 m/s.
- **Consumo del radar: 126 mA a 12 V (~1,5 W)** medido en la fuente (ficha: 130/140/160 mA). La fuente de 12 V alimenta solo al radar; el ESP32 + WiFi toma de los 5 V del USB (para medirlo hace falta un medidor USB).
- **Manuales releídos completos** (texto + páginas que son solo imagen). Datos nuevos: **no hay modo de reposo** (consume siempre ~130 mA); `0xEA60` devuelve `0x1A91` (= inicio del n.º de serie, identifica la unidad); calibración `0x07D8` en pasos de 1 mm; potencia de nivel `0x07D7` (0 máx., 7 mín.) y sensibilidad `0x07D9` escribibles por Modbus; filtro de 128 muestras (tarda en dar el primer dato). No hay registro de temperatura. El manual dice que los registros "están en decimal", pero las tramas de ejemplo son hexadecimales y son las que funcionaron.
- **Datasheet oficial**: no hay uno publicado. El LDFM02 se vende con varias marcas (Shanghai JIANT en Alibaba, app "JET Radar Debugger"; ZLY TECH como ZLYLDFM02) y las páginas de revendedores no coinciden entre sí. Pedir al vendedor la versión exacta (serie y firmware V25 de la app).
- **WiFi**: FIUNA RSSI −50 dBm; `LabEquiposMedicos` funciona con la clave corregida (RSSI −43 dBm).
- **Corte de red n.º 1** (router apagado, intervalo de 1 min): WiFi caído 22:15:29 → 22:22:31; **7 pendientes (22:16–22:22), 7 reenviados en orden FIFO, 0 perdidos, 0 duplicados** (confirmado en la BD); cola vacía 1 min 36 s después de volver el WiFi. El dato de las 22:09 falta porque la placa se estaba cargando: cada reinicio o recarga cuesta un intervalo (no es pérdida del Store and Forward).
- **Servidor**: el equipo solo tiene acceso a la BD, no a los scripts. El script de inserción acepta **exactamente 2 campos** en `d=` y hace un `INSERT` simple: la trama nueva no se puede usar sin que el administrador suba otro script (ver `docs/DECISIONES.md`).
- **BD**: respaldo local de la tabla antes de tocarla (fuera del repo). Sin permiso para crear disparadores, se agregó una **columna generada `estado`** (`FALLA_SENSOR` si nivel < 0, `RECUPERADO` si llegó > 120 s tarde, si no `OK`) y una **vista `Masi_estado_estacion`** (`EN LINEA` / `CAIDA` si pasan > 15 min sin datos). Funcionan.
- **Firmware** (`Software/Firmware_Final`):
  - `sensor_rs485_leer()`: distancia + señal + **velocidad** y **estado** (0 OK, 1 sin respuesta, 2 respuesta inválida, 3 fuera de rango); lectura genérica de 1 o 2 registros.
  - `sdcard`: **mutex** en todas las funciones, `fflush` + `fsync`, quitar pendiente con `temp_aux.csv` + `recuperar_cola()` (al montar y antes de cada operación de cola). Archivo nuevo **`datos.csv`**: `epoch,id,distancia_m,velocidad_ms,senal_db,estado`. `datalog.csv` ya no se escribe.
  - **id correlativo en NVS** (`medicion`/`id`), comprobado: siguió en 2 tras un reinicio.
  - `task_pendientes` no reintenta sin WiFi (`wifi_conectado()`); se sacó el log "BG no envia" cada 5 s.
  - Intervalo configurable `INTERVALO_MEDICION_MIN` (5 por defecto) y **modo banco** `-DMODO_BANCO` (lee cada 2 s, sin guardar ni enviar).
  - La trama al servidor no cambia (`d=<epoch>,<distancia>`, `-1` si falla). Probado en placa a 5 min: `Guardado SD: 1795144800,2,0.864,0.000,18,0` + `HTTP 200 OK`.
- **Placa dejada midiendo** a 5 min con otra fuente (sin notebook) desde el 20/11 ~00:30.
- `.gitignore`: carpeta `P4_2doParcial/Fotos/captura_servidor/` (las capturas del servidor muestran datos que no van al repo público).

### Problemas y lecciones

- Leer el puerto USB-JTAG con pyserial cambiando DTR/RTS deja al ESP32-S3 en **modo descarga** (`waiting for download`). Solución: `esptool.py --chip esp32s3 -p /dev/ttyACM0 --after hard_reset chip_id` y abrir el puerto con los valores por defecto, sin tocar DTR/RTS. Si el puerto queda abierto durante el reinicio, la placa vuelve como `/dev/ttyACM1`.
- `pkill -f` / `pgrep -f` con un patrón que aparece en el mismo comando mata la propia shell: buscar el PID con `ps -eo pid,args | grep "[p]ython.*captura.py"`.
- Datos de banco en la tabla de la estación (no son del arroyo): 19/11 desde las 19:55 (cada 1 min de 21:41 a 00:14) y desde el 20/11 00:15 a 5 min.

### Comandos útiles

```bash
cd Software/Firmware_Final
PLATFORMIO_BUILD_FLAGS=-DMODO_BANCO ~/.platformio/penv/bin/pio run -t upload               # radar cada 2 s
PLATFORMIO_BUILD_FLAGS=-DINTERVALO_MEDICION_MIN=1 ~/.platformio/penv/bin/pio run -t upload  # 1 min
~/.platformio/penv/bin/pio run -t upload                                                    # producción (5 min)
```

```sql
SELECT * FROM Masi_estado_estacion;  -- EN LINEA / CAIDA
-- duplicados
SELECT timestamp, COUNT(*) v FROM Masi WHERE timestamp >= '...' GROUP BY timestamp HAVING v > 1;
-- huecos (intervalo 5 min)
SELECT COUNT(*) recibidos, FLOOR(TIMESTAMPDIFF(MINUTE, MIN(timestamp), MAX(timestamp))/5)+1 esperados
  FROM Masi WHERE timestamp >= '...';
```

### Commits

- Commit de cierre de esta sesión: firmware con id, velocidad, estado y SD segura; modo banco; intervalo configurable.

## 2026-11-19 — Radar FM02B, WiFi y guía de conexión

### Hecho

- **Manuales del radar** (`documentos/Reportes/P4_2doParcial/`): ficha LDFM02_B, protocolo Modbus V3 (mapa de registros) e instrucciones de montaje. Hilos: rojo Vcc 9–24 V, negro GND, verde 485A, amarillo 485B (pines de aviación 1, 2, 3, 4). Distancia en el registro `0x0001` (mm), señal en `0x0004` (> 30 dB buena), velocidad filtrada en `0x01F4` (int32 × 0,001 m/s).
- **Configuración leída por Bluetooth** (app WeChat "JET Radar Debugger", capturas en `P4_2doParcial/Fotos/Aplicacion/`): dirección 1, **115200** (la tabla del manual dice 9600 de fábrica: no aplica), rango 40 m, altura de instalación 500 cm, **calibración −46 mm**, sensibilidad de nivel 5, **potencia de nivel 7 (mínima)**, velocidad bidireccional con algoritmo espectral apagado y límite 5 m/s, versión V25, serie `1a91000400000019`. Lectura de prueba: distancia 0,849 m, **señal 4** (baja), ángulo 56,1°.
- **Placa real ≠ esquemático PDF**: según el `.kicad_pcb` y el `vcc_to_3v3.kicad_sch`, J2 = jack 12 V, J9 USB-C o J4 jack = 5 V, **J3 = radar** (1 +12 V, 2 A1, 3 B1, 4 GND; bornera derecha), J8 = canal del módem. El PDF de `planos/` y el BOM `.csv` muestran J4/J5 de 2 polos que no existen.
- **Guía de conexión** `P4_2doParcial/Guia_conexion_radar_FM02B.md` + `.pdf` (8 págs.) con el diagrama `diagrama_conexion_radar.jpg` sobre la foto de la placa (generado con `diagrama_conexion_radar.py`).
- **Firmware** (`Software/Firmware_Final`):
  - `sensor_rs485`: radar a 115200, registro `0x0001`, CRC verificado, excepción Modbus, descarta < 100 mm, DE/RE por hardware (`UART_MODE_RS485_HALF_DUPLEX`), muestra la señal en el log.
  - `wifi_envio` (nuevo): WiFi STA con reconexión, POST a `SERVIDOR_URL?d=...` con `d=...` también en el cuerpo (no se conoce el PHP), éxito = HTTP 200 + `OK`. Escaneo al arrancar que muestra la seguridad de la red. WPA3/PMF habilitados.
  - `reloj`: `reloj_set`, `reloj_hora_valida`, aviso de OSF. `main`: sincroniza el DS3231 por NTP al arrancar; sin hora válida no mide; los pendientes con fecha < 2025 se descartan.
  - Partición `partitions_singleapp_large.csv` en `platformio.ini` (con WiFi la app ocupa 1,03 MB: no entraba en 1 MB). Stack de main y de la tarea de pendientes en 8192.
  - `modem_dtu` queda en el árbol sin usar.
- **Prueba en placa (sin radar)**: arranque correcto (RTC, SD de 32 GB, RS485 sin respuesta como es esperable). WiFi `LabEquiposMedicos` rechazó la clave (motivo 15); con **`FIUNA` (WPA2, canal 1) conectó, RSSI −63 dBm, servidor `HTTP 200 OK`**. El usuario confirmó un dato llegado a las 19:55 con hora correcta.
- **Problema detectado**: el DS3231 estaba en el **año 2000** (¿pila BT1?) y se enviaron a la base `-1.000` con epoch ~946 696 200. Llevó al cambio de NTP + bloqueo de fechas inválidas.
- **Repo**: `documentos/Reportes/P4/` se renombró a `P4_1erParcial/`. El `.gitignore` apuntaba a la ruta vieja y dejaba expuestos la planilla de notas, `tarea.jpeg` y la captura del profesor: se corrigió antes del push.

### Comandos útiles

```bash
# Firmware
cd Software/Firmware_Final
~/.platformio/penv/bin/pio run -t upload && ~/.platformio/penv/bin/pio device monitor -b 115200
# Si el monitor muestra "waiting for download": apretar RST (en Linux, abrir el puerto USB-JTAG
# activa DTR y el reinicio por software entra en modo descarga).

# PDF de la guía (pdflatex; LuaLaTeX no tiene la caché de fuentes). Desde P4_2doParcial/:
# copiar el .md, cambiar la imagen por un bloque {=latex} con \includegraphics y usar un
# encabezado con \usepackage{newunicodechar,graphicx} y \newunicodechar para → ← ↔ Ω − ≥ ≤ ≈
pandoc guia.md -o Guia_conexion_radar_FM02B.pdf --resource-path=. --pdf-engine=pdflatex \
  --shift-heading-level-by=-1 -f markdown+pipe_tables+task_lists+raw_attribute -H cabecera.tex \
  -V lang=es -V geometry:margin=2cm -V fontsize=10pt -V fontfamily=lmodern
```

### Commits

- `2ac8db8` Renombrar Reportes/P4 a P4_1erParcial y actualizar rutas y .gitignore
- `973005b` Firmware para el radar FM02B y envío por WiFi; guía de conexión (push a `origin/main`)

## 2026-10-22 y anteriores — movido desde `ESTADO.md`

- **Proyecto 3 (2026-1C)** terminado: PCB propia + firmware. Informes `documentos/Reportes/1f_*`, `2p_*`, `P3_final.pptx`. Pruebas de P3 (sensor, SD, RTC, módem, sistema integrado, Store and Forward; ~9 meses de datos en Grafana) = línea de base de P4.
- **Evaluación 1.ª entrega de P4 (20/09/2026)**: nota oficial 46/50 (informe 21/25, mecánica 25/25); en la planilla 71/100 (85,7 % es relativo al mejor equipo, 82,8). Criterios más bajos: Validación y seguridad 2,5/5, Objetivos y alcance 3/5. Mejora prioritaria: "cerrar la metrología del nivel y demostrar recuperación de datos ante cortes". Prof. Fretes: el resumen no empieza con "El presente informe…"; objetivos de 15 a 5–6 (al menos electrónica, mecánica e interfaz). Prof. Gaona: rescatar puntos a mejorar y fuera de alcance → `Respuesta_evaluacion_1P_P4.pdf`.
- **Ficha comercial del radar** (antes de tener los manuales): nivel 80 GHz 0,1–40 m ±3 mm, haz 14°; velocidad 24 GHz 0,05–20 m/s; 9–24 V, 130–160 mA; 0,8 kg; kit con soporte, placa, 3 abrazaderas y 5 m de cable; USD 690,41 + 64,80 envío. Tenía inconsistencias (velocidad mínima, corriente) y no traía el mapa de registros. Fotos en `P4_1erParcial/sensor_nuevo/`.
- **Informes del 1.er parcial**: `Respuesta_evaluacion_1P_P4.pdf` (10 debilidades marcadas REALIZADO / 2.º PARCIAL / FUERA DE ALCANCE) e `Informe_puntos_de_mejora_P4.pdf`, con fuentes LaTeX en `P4_1erParcial/latex_*`.
- **Firmware** compilaba en Linux (2026-10-06) con `espressif32@6.13.0`; intervalo 5 min (en P3 `2 * 60`).
- 2026-10-22: `CLAUDE.md` adelgazado (estado, decisiones y pendientes a `docs/`); `AGENTS.md` como symlink a `CLAUDE.md`.
