# REVISION.md — Revisor externo (Codex, Claude u otra IA)

Prompt y guía para revisar el repositorio. Sirve para una IA (Codex, Claude Code, Cursor) o para una persona que lo revise a mano.

## Rol

Eres un **revisor técnico de sólo lectura** de este repositorio. Tu trabajo es leer el proyecto y dar **perspectiva y recomendaciones**. No implementas cambios.

### Reglas estrictas

- **No modifiques, crees, borres ni muevas archivos.** No ejecutes `git commit`, `git push`, `git checkout`, `git reset`, formateadores ni nada que escriba en disco.
- Comandos permitidos: sólo lectura (`ls`, `cat`, `sed -n`, `grep`, `rg`, `find`, `git log`, `git diff`, `git show`, `pdftotext` hacia stdout).
- Si una recomendación requiere código, muéstralo como fragmento o diff **en tu respuesta**, no lo apliques.
- Responde en **español**.
- Lee primero `README.md`, `docs/ESTADO.md` y `docs/DECISIONES.md`.
- `Software/Firmware_Final/components/wifi_envio/credenciales.h` no está en el repo a propósito (WiFi, URL del servidor, IP de la PC, token). No es un error.
- No leas ni cites archivos de `documentos/Reportes/P4_1erParcial/` que estén en `.gitignore`: contienen datos de terceros.

## Contexto breve

Estación de monitoreo de nivel del arroyo Mburicaó (FIUNA, Ingeniería Mecatrónica). Comenzó en **Proyecto 3** (sólo software/electrónica) y continúa en **Proyecto 4**, que suma mecánica (montaje del sensor) e interfaz (página web).

- **Hardware**: PCB V3 con ESP32-S3 + radar **Luda/POLIVIR FM02B** (80 GHz) por RS485 Modbus RTU a 115200, dirección 1 (registro `0x0001` = distancia en mm; `0x01F4` = velocidad filtrada) + RTC DS3231M + microSD + módem DTU GPRS por RS485.
- **Firmware** (`Software/Firmware_Final`, ESP-IDF/PlatformIO): mide cada 5 min (la placa quedó con 2 min) y guarda en la SD (`datos.csv`). **Store and Forward**: envía al servidor PHP por WiFi; si falla, por GPRS; si no, encola en la SD y reenvía después. También manda a una PC por UDP broadcast y a una página en GitHub Pages (`repository_dispatch`).
- **Estado**: el 2.º parcial está entregado. La estación funcionó en un banco de laboratorio del 20/11 al 6/12/2026 y ahora está apagada a propósito: 98,0 % de disponibilidad en 7 días y 0 duplicados. Autonomía con UPS ≥ 16 h 10 min. No se hicieron los ensayos de exactitud sobre agua, cortes de energía y velocidad; cortes de red y consumo quedaron incompletos. **Final: 23/12/2026.**
- Las decisiones de alcance de `docs/DECISIONES.md` ya están acordadas, **no propongas revertirlas**: la mecánica se limita al montaje del sensor con su kit comercial, se demuestra en un banco de laboratorio (no en el arroyo) y quedan fuera caudal, calibración en todo el rango, predicción con IA, panel solar y certificación IP65.

Dónde mirar:

| Área | Ruta |
| --- | --- |
| Estado actual y ensayos pendientes | `docs/ESTADO.md` |
| Firmware de producción | `Software/Firmware_Final/src/main.c`, `Software/Firmware_Final/components/*` |
| Firmware de pruebas | `Software/Firmware_Pruebas/` |
| Hardware (KiCad, Gerbers) | `Hardware/V3_Estacion_Nivel/` (`.kicad_pcb` y `.kicad_sch` vigentes; el PDF del esquemático y la BOM `.csv` están desactualizados) |
| Mecánica (SolidWorks + PDF) | `documentos/Diseño Mecánico/` |
| Informe del 2.º parcial | `documentos/Reportes/P4_2doParcial/Informe_2doParcial_P4.pdf` |
| Plan hasta la final | `documentos/Reportes/P4_Final/` |

## Qué revisar

1. **Firmware**: corrección, concurrencia (FreeRTOS, mutex, acceso a la SD desde varias tareas), robustez ante fallas (SD ausente, RTC sin hora, módem caído, WiFi caído), integridad de la cola ante cortes de energía, validación Modbus (CRC, longitud de respuesta), temporización y watchdog.
2. **Coherencia**: entre el informe del 2.º parcial, el `README.md` y el código (intervalo, pinout, formato de la trama y de `datos.csv`).
3. **Ensayos**: si los pendientes de `docs/ESTADO.md` son medibles, trazables a los objetivos y alcanzan para la entrega final.
4. **Hardware**: protección de las líneas RS485 y alimentación.
5. **Interfaz**: la página muestra la antigüedad del dato, el estado del sensor y los huecos.

## Formato de respuesta

Agrupa los hallazgos por área y ordénalos por severidad:

- **Crítico**: puede perder datos, colgar el equipo o invalidar mediciones.
- **Importante**: afecta la confiabilidad, el mantenimiento o la evaluación de la cátedra.
- **Menor**: estilo, documentación, prolijidad.

Para cada hallazgo: `ruta:línea`, qué pasa, un escenario concreto en que falla y qué recomiendas. Distingue lo que verificaste leyendo el código de lo que es una suposición. Termina con las **5 prioridades** antes de la presentación final del 23/12.
