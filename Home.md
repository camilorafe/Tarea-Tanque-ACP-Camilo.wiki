# Gemelo digital del control de nivel de un tanque de líquido químico ACP

**Autor:** Camilo Ramírez Fernández
**Universidad:** Universidad de La Sabana
**Curso:** Automatización y Control de Procesos
**Actividad:** Gemelo digital de la automatización de RA2.3
**Herramientas:** CODESYS 3.5 (Control Win V3, ladder, HMI), ESP32 (Arduino / Modbus TCP / MQTT), Ubidots STEM, Python (emulador y pruebas)

> Esta página es la síntesis del gemelo digital. La entrega anterior (lógica combinacional, tabla de verdad, mapas de Karnaugh, CODESYS, OpenPLC y montaje con Arduino Uno) se conserva íntegra en [RA2.3 Lógica combinacional (entrega anterior)](RA2.3-Logica-combinacional-entrega-anterior). El código está en el [repositorio](https://github.com/camilorafe/Tarea-Tanque-ACP-Camilo) y el guion de la sustentación en [Guion de sustentación](Guion-de-sustentacion).

---

## Contenido

1. Qué es el gemelo digital en este proyecto
2. Fase de diseño
3. Fase de implementación
4. Fase de validación
5. Estado de la entrega y trabajo pendiente
6. Conclusiones
7. Uso de herramientas de apoyo
8. Referencias

---

## 1. Qué es el gemelo digital en este proyecto

En RA2.3 existían dos activos **desconectados**: el montaje físico (Arduino Uno con OpenPLC, 3 interruptores y 5 LEDs) y la HMI de CODESYS, donde los sensores se simulaban con interruptores en pantalla. El gemelo digital los une: **lo que pasa en el tanque físico se refleja en la HMI y en la nube, y una orden dada desde la nube recorre todo el sistema hasta los LEDs físicos**.

| Activo | Papel en el gemelo | Tecnología |
|---|---|---|
| Activo físico | Sensores B1, B2, B3 (interruptores) y lámparas H1..H5 (LEDs) | Cableados a un ESP32 |
| Microcontrolador puente | Lee sensores, enciende LEDs, expone todo por **Modbus TCP** y habla **MQTT** con Ubidots | ESP32 (firmware Arduino). Sin hardware: emulador en Python con el mismo mapa Modbus |
| Activo virtual | El PLC: ejecuta el ladder de 5 renglones y muestra el tanque en `HMI_Tanque` | CODESYS Control Win V3 como **Modbus TCP Master** |
| Plataforma IoT | Dashboard del tanque y mandos para modificar su estado | Ubidots STEM |

![Arquitectura del gemelo digital](img/arquitectura_gemelo.png)

**Flujo de datos de un ciclo:**

```mermaid
sequenceDiagram
    participant F as Activo físico (interruptores/LEDs)
    participant E as ESP32 puente
    participant C as CODESYS (ladder + HMI)
    participant U as Ubidots
    F->>E: GPIO: B1, B2, B3
    C->>E: Modbus FC02 lee discrete inputs 0..2 (cada 100 ms)
    Note over C: ladder calcula H1..H5 y la HMI pinta el tanque
    C->>E: Modbus FC15 escribe coils 0..4 (H1..H5)
    E->>F: GPIO: LEDs H1..H5
    E->>U: MQTT publica b*, h*, estado, nivel (al cambiar)
    U-->>E: MQTT modo_remoto / b*_cmd / nivel_cmd
    Note over E: si modo_remoto = 1 los sensores efectivos son los de la nube
```

---

## 2. Fase de diseño

### 2.1 Requisitos derivados del enunciado

| # | Requisito | Decisión de diseño |
|---|---|---|
| 1 | Usar/modificar el activo físico de RA2.3 | Se conservan interruptores y LEDs; el Arduino Uno + OpenPLC se sustituye por el ESP32, que además de I/O tiene WiFi. El proyecto OpenPLC se mantiene en el repositorio como referencia |
| 2 | Usar/modificar el activo virtual (HMI CODESYS) | El ladder no cambia. Se agrega un maestro Modbus TCP y las variables `B1..B3` / `H1..H5` se mapean a los canales. La HMI gana un modo remoto |
| 3 | Conectar ambos por ESP32/Arduino con Modbus | El ESP32 es **servidor Modbus TCP** (puerto 502) y CODESYS es el **maestro**. Se eligió TCP sobre RTU porque CODESYS Control Win y el ESP32 comparten la red WiFi y no hace falta conversor de niveles ni USB-serie |
| 4 | Publicar el estado en una plataforma IoT | ESP32 publica por MQTT a Ubidots solo al cambiar el estado, más un latido cada 30 s (cuota del plan STEM) |
| 5 | Modificar el estado desde la plataforma IoT | Variables de mando `modo_remoto`, `b1_cmd`, `b2_cmd`, `b3_cmd`, `nivel_cmd`. Con `modo_remoto = 1` el puente toma los sensores de la nube en lugar de los interruptores, y el cambio se propaga a CODESYS, a la HMI y a los LEDs |

### 2.2 Dónde corre la lógica y por qué

La lógica combinacional (tabla de verdad de RA2.3) corre **en CODESYS**, que es el controlador del gemelo: lee los sensores por Modbus, resuelve los 5 renglones y escribe las lámparas. Así la HMI muestra exactamente lo que el PLC decidió.

El ESP32 tiene **la misma lógica como respaldo**: si CODESYS deja de escribir las coils durante más de 3 s (*watchdog*, registro `watchdog_ms`), el puente enciende los LEDs con su lógica local. El activo físico nunca queda con lámparas congeladas si se cae la red o se detiene el PLC. Este comportamiento se verifica en la prueba P3.

### 2.3 Mapa de registros Modbus (contrato entre los tres actores)

El mapa es idéntico en el firmware del ESP32 y en el emulador; CODESYS y Ubidots no distinguen cuál está conectado.

![Mapa Modbus](img/mapa_modbus.png)

- **Discrete inputs 0..2:** sensores efectivos. Es lo que lee el ladder.
- **Coils 0..4:** lámparas. CODESYS las escribe cíclicamente (ese flujo es el *watchdog*).
- **Coils 8..11 y holding register 0:** mandos. Los escribe Ubidots (por MQTT, dentro del puente) o la HMI de CODESYS (por Modbus). Ambos caminos llegan al mismo lugar.
- **Input registers 0..1:** `estado` (0 vacío, 1 muy bajo, 2 correcto, 3 muy alto, 4 error) y `nivel` en % para el widget de tanque.

### 2.4 Variables en Ubidots

| Variable | Dirección | Publicada por | Uso en el dashboard |
|---|---|---|---|
| `b1`, `b2`, `b3`, `h1`..`h5` | puente → nube | puente | indicadores |
| `estado`, `nivel` | puente → nube | puente | widget *Tank* y métrica |
| `plc_activo` | puente → nube | puente | indica que CODESYS está escribiendo |
| `modo_remoto` | nube → puente | usuario (*Switch*) | habilita los mandos |
| `b1_cmd`, `b2_cmd`, `b3_cmd` | nube → puente | usuario (*Switch*) | permite forzar combinaciones imposibles (H5) |
| `nivel_cmd` | nube → puente | usuario (*Slider* 0..3) | fija B1..B3 de forma coherente |

### 2.5 Conexiones del activo físico al ESP32

```
Entradas (B1, B2, B3 -> GPIO 32, 33, 25):
   3V3 ---[ interruptor ]---+--- GPIO
                            |
                         [ 10 kΩ ]
                            |
                           GND
Salidas (H1..H5 <- GPIO 26, 27, 14, 12, 13):
   GPIO ---[ 220 Ω ]---[ LED ]--- GND
```

Es el mismo esquema de RA2.3 con dos cambios: 3,3 V en lugar de 5 V (el ESP32 no tolera 5 V en sus entradas) y los pines del ESP32.

---

## 3. Fase de implementación

### 3.1 Firmware del ESP32 (`firmware/esp32_puente_tanque/`)

Sketch de Arduino con las librerías **modbus-esp8266** (servidor Modbus TCP) y **PubSubClient** (MQTT). El `loop()` de 20 ms hace, en orden: leer interruptores → elegir sensores efectivos (físicos o remotos) → calcular la lógica local → decidir si manda el PLC o el respaldo (*watchdog*) → escribir LEDs → refrescar las tablas Modbus → atender MQTT y publicar si algo cambió.

```cpp
void logicaTanque(bool b1, bool b2, bool b3, bool h[5]) {
  h[2] = b3 && b2 && b1;                              // H3 muy alto
  h[0] = !b3 && b2 && b1;                             // H1 correcto
  h[1] = !b3 && !b2 && b1;                            // H2 muy bajo
  h[3] = !b3 && !b2 && !b1;                           // H4 vacío
  h[4] = (b3 && !b2) || (b3 && !b1) || (b2 && !b1);   // H5 error (Karnaugh)
}
```

Las credenciales (WiFi y token) van en `config.h`, que no se sube al repositorio.

### 3.2 Emulador del puente (`emulador/esp32_sim.py`)

Como ya no se dispone del montaje físico, se escribió un emulador en Python que **reproduce el firmware en el PC**: un panel con los 3 interruptores, los 5 LEDs y el dibujo del tanque, un servidor Modbus TCP implementado desde cero (funciones 01, 02, 03, 04, 05, 06, 15 y 16) con el mismo mapa de registros, y el mismo cliente MQTT hacia Ubidots. Cambiar del emulador al ESP32 real solo requiere cambiar la IP en CODESYS.

![Panel físico emulado](img/panel_fisico_emulado.png)

*Panel emulado en modo remoto: Ubidots fijó nivel 2, CODESYS (o la lógica local) encendió H1 y el tanque muestra 66 %.*

### 3.3 Activo virtual: CODESYS como Modbus TCP Master (`codesys/README_CODESYS.md`)

1. Arrancar **CODESYS Control Win V3 x64** desde el SysTray (la simulación no abre sockets Modbus) y conectarse al dispositivo.
2. Árbol de dispositivos: `Device > Ethernet > Modbus_TCP_Master > ESP32_Tanque` (Modbus TCP Slave, IP del ESP32 o del PC con el emulador, puerto 502, unit ID 1).
3. Canales del esclavo:

| Canal | Función Modbus | Offset | Longitud | Variables de `PLC_PRG` |
|---|---|---|---|---|
| Sensores | Read Discrete Inputs (02), cíclico 100 ms | 0 | 3 | `B1_Vacio`, `B2_Minimo`, `B3_Desborde` |
| Lámparas | Write Multiple Coils (15), cíclico 100 ms | 0 | 5 | `H1_Correcto` … `H5_Error` |
| Estado | Read Input Registers (04), 500 ms | 0 | 2 | `Estado_Tanque`, `Nivel_Pct` |
| Mandos lectura | Read Coils (01), 500 ms | 8 | 4 | `B1_Cmd_Lee` … `Modo_Remoto_Lee` |
| Mandos escritura | Write Multiple Coils (15), flanco de `Enviar_Mandos` | 8 | 4 | `B1_Cmd`, `B2_Cmd`, `B3_Cmd`, `Modo_Remoto` |

4. En *I/O Mapping* se mapean **las variables existentes** de `PLC_PRG` (no se crean direcciones `%IX`), con *Always update variables = Enabled 2*. El ladder de RA2.3 queda intacto.
5. HMI: los interruptores que antes escribían `B1..B3` pasan a escribir `B1_Cmd..B3_Cmd`; se añaden el interruptor *Modo remoto*, el botón *Enviar* y un texto con `Texto_Estado`. Las lámparas y los niveles del tanque no cambian: ahora reflejan lo que llega del ESP32.

### 3.4 Plataforma IoT: Ubidots (`docs/UBIDOTS.md`)

Broker `industrial.api.ubidots.com:1883`, usuario = token. Publicación en `/v1.6/devices/tanque-acp` y suscripción a `/v1.6/devices/tanque-acp/<variable>/lv` para los cinco mandos. Dashboard: widget *Tank* (`nivel`), cinco *Indicators* (`h1`..`h5`), *Switch* `modo_remoto`, tres *Switch* `b*_cmd`, *Slider* `nivel_cmd` y un gráfico histórico de `estado`.

### 3.5 Pruebas automáticas (`pruebas/test_gemelo.py`)

Script que **hace el papel de CODESYS** con la librería pymodbus: lee los *discrete inputs*, resuelve el ladder y escribe las *coils*, igual que lo hará el maestro Modbus del PLC. Sirve para validar el puente (real o emulado) sin depender de la GUI de CODESYS y para dejar evidencia reproducible.

---

## 4. Fase de validación

Ejecución del 2 de noviembre de 2026 contra el emulador (`127.0.0.1:5020`). Informe completo en `pruebas/resultados/resultados.md`.

### P1. Tabla de verdad a través de Modbus

Para cada combinación se fijan B1..B3 por el canal de mando (el mismo que usa Ubidots), el PLC simulado lee los *discrete inputs*, ejecuta los 5 renglones y escribe H1..H5; luego se leen de vuelta las coils y el registro `estado`.

| # | B3 | B2 | B1 | Esperada | Coils leídas (H1..H5) | `estado` | `nivel` % | Resultado |
|---|----|----|----|----------|------------------------|----------|-----------|-----------|
| 0 | 0 | 0 | 0 | H4 (vacío) | 00010 = H4 | 0 | 0 | ✅ |
| 1 | 0 | 0 | 1 | H2 (muy bajo) | 01000 = H2 | 1 | 33 | ✅ |
| 2 | 0 | 1 | 0 | H5 (error) | 00001 = H5 | 4 | 50 | ✅ |
| 3 | 0 | 1 | 1 | H1 (correcto) | 10000 = H1 | 2 | 66 | ✅ |
| 4 | 1 | 0 | 0 | H5 (error) | 00001 = H5 | 4 | 50 | ✅ |
| 5 | 1 | 0 | 1 | H5 (error) | 00001 = H5 | 4 | 50 | ✅ |
| 6 | 1 | 1 | 0 | H5 (error) | 00001 = H5 | 4 | 50 | ✅ |
| 7 | 1 | 1 | 1 | H3 (muy alto) | 00100 = H3 | 3 | 100 | ✅ |

![P1 tabla de verdad](img/p1_tabla_verdad.png)

### P2. Modificar el estado del tanque desde el canal remoto (camino Ubidots → puente → PLC)

| Paso | Acción | Observado | Resultado |
|---|---|---|---|
| 1 | `modo_remoto = 0` | DI `modo_remoto` = 0 | ✅ |
| 2 | `modo_remoto = 1`, `nivel_cmd = 2` | B1B2B3 = 110, estado = CORRECTO | ✅ |
| 3 | `nivel_cmd = 3` | estado = MUY_ALTO | ✅ |
| 4 | solo `b2_cmd = 1` (sensor dañado) | estado = ERROR | ✅ |

### P3. Watchdog: pérdida del PLC

| Momento | Sensores | Lámparas H1..H5 | Comentario |
|---|---|---|---|
| PLC escribiendo | B = 100 | 01000 | H2 escrita por el PLC |
| PLC detenido, t < watchdog | B = 111 | 01000 | se conserva la última escritura del PLC |
| PLC detenido, t > watchdog | B = 111 | 00100 | la lógica local del ESP32 toma el control (H3) |

Resultado: ✅. El activo físico sigue siendo seguro aunque el activo virtual desaparezca.

### P4. Latencia Modbus

Un ciclo completo (leer sensores, escribir lámparas, leer lámparas = 3 transacciones) sobre el emulador en el mismo PC:

| n | media | mediana | p95 | máx |
|---|---|---|---|---|
| 100 | 2,79 ms | 2,77 ms | 3,15 ms | 3,56 ms |

![P4 latencia](img/p4_latencia.png)

Con el ESP32 por WiFi se esperan decenas de milisegundos, muy por debajo de los 100 ms del ciclo configurado en CODESYS.

### P5. Validación con CODESYS real (lazo físico → virtual → físico)

Con CODESYS Control Win V3 conectado al puente por Modbus TCP (`127.0.0.1:502`, canales *Sensores* FC02 y *Lámparas* FC15 cada 100 ms) se accionaron los interruptores del panel y se observó, a la vez, la HMI de CODESYS (izquierda) y el panel del activo físico (derecha). En la barra inferior del panel se lee `PLC ACTIVO`: las lámparas que muestra son las coils que escribió CODESYS, no la lógica local.

| Interruptores | HMI CODESYS + panel físico | Resultado |
|---|---|---|
| B1 = 1 | ![muy bajo](img/val_muy_bajo_h2.png) | `B1_Vacio` llega por Modbus, el ladder enciende `H2_MuyBajo`, la HMI pinta un nivel y el LED H2 del panel se enciende. Estado MUY_BAJO, 33 %. ✅ |
| B1 = B2 = 1 | ![correcto](img/val_correcto_h1.png) | `H1_Correcto` en la HMI y en el panel. Estado CORRECTO, 66 %. ✅ |
| B1 = B2 = B3 = 1 | ![muy alto](img/val_muy_alto_h3.png) | `H3_MuyAlto` en la HMI y en el panel. Estado MUY_ALTO, 100 %. ✅ |
| B2 = B3 = 1, B1 = 0 | ![error](img/val_error_h5.png) | Combinación imposible: `H5_Error` en la HMI y LED H5 en el panel. Estado ERROR. ✅ |

### P6. Publicación y mando desde Ubidots

Verificación hecha con la API de Ubidots mientras CODESYS estaba conectado (2 de noviembre de 2026):

| Paso | Acción en la nube | Valores leídos en Ubidots después | Resultado |
|---|---|---|---|
| 0 | Estado inicial (interruptores en 111) | `plc_activo` = 1, `estado` = 3, `nivel` = 100 | Publicación correcta, CODESYS escribiendo ✅ |
| 1 | `modo_remoto` = 1, `nivel_cmd` = 2 | `b1 b2 b3` = 1 1 0, `h1` = 1, `estado` = 2, `nivel` = 66, `plc_activo` = 1 | La orden de la nube llegó al puente, CODESYS la leyó como sensores, su ladder encendió H1 y el resultado volvió a la nube ✅ |

**Dashboard de Ubidots** ("Gemelo digital tanque ACP"): widget *Tank*, *Indicators* `h1`..`h5`, *Switch* `modo_remoto` y *Slider* `nivel_cmd`. En la captura el switch está en ON y el slider en 2, es decir, el tanque está siendo gobernado desde la nube.

| | |
|---|---|
| ![dashboard 1](img/val_dashboard_1.png) | ![dashboard 2](img/val_dashboard_2.png) |

**Árbol de dispositivos de CODESYS** con el activo virtual en línea: `Device [Conectado] (CODESYS Control Win V3 x64)`, `Application [ejecutar]`, `HMI_Tanque` y, bajo `Ethernet`, el `Modbus_TCP_Client` (maestro) con el esclavo `Modbus_TCP_Server`, que representa al puente ESP32. En el momento de esta captura el emulador del puente estaba cerrado, por eso el esclavo muestra el triángulo rojo de "sin conexión"; con el puente abierto el icono pasa a verde, como se comprueba en las capturas de P5 (`PLC ACTIVO`, `clientes=1`).

![árbol CODESYS](img/val_arbol_codesys.png)

---

## 5. Estado de la entrega y trabajo pendiente

- **Hecho y verificado:** firmware del ESP32, emulador con el mismo contrato Modbus, cliente Ubidots, CODESYS Control Win V3 configurado como Modbus TCP Master y conectado al puente (P5), publicación y mando desde Ubidots (P6), pruebas automáticas P1 a P4 (todas pasan).
- **Pendiente:** si se recupera el montaje, repetir P1 con el ESP32 real cambiando solo la IP en CODESYS.
- **Limitación conocida:** el montaje físico de RA2.3 ya no está disponible, por eso el activo físico se demuestra con el emulador. El firmware real está escrito con el mismo mapa de registros, pero no ha sido probado en placa.

---

## 6. Conclusiones

- Un gemelo digital no exige rehacer la automatización: el ladder de RA2.3 se reutilizó sin cambios y solo se añadió una capa de comunicación (Modbus) y una de conectividad (MQTT).
- Definir primero el **mapa de registros Modbus** como contrato permitió desarrollar en paralelo el firmware, el emulador, la configuración de CODESYS y el dashboard, y validar cada pieza por separado.
- Separar "sensores físicos" de "sensores efectivos" (con `modo_remoto`) es lo que hace posible modificar el estado del tanque desde la nube sin tocar el cableado ni el PLC.
- El *watchdog* con lógica local en el ESP32 evita que una caída del PLC o de la red deje el activo físico en un estado inseguro.
- El emulador permitió validar el sistema completo sin hardware; con el ESP32 real el único cambio es la IP del esclavo en CODESYS.

---

## 7. Uso de herramientas de apoyo

Para esta fase utilicé Claude (Anthropic) como asistente para estructurar la arquitectura, escribir el firmware, el emulador y las pruebas, y redactar esta wiki. La configuración de CODESYS, la cuenta de Ubidots, la ejecución de las pruebas y la sustentación las realizo yo en mi computador.

---

## 8. Referencias

[1] IEC, *Programmable controllers – Part 3: Programming languages*, IEC 61131-3, 2013.

[2] Modbus Organization, *MODBUS Application Protocol Specification V1.1b3*, 2012. Disponible en: `https://modbus.org/specs.php`

[3] CODESYS Group, "CODESYS Modbus TCP Master" (hoja de datos y ayuda en línea). Disponible en: `https://store.codesys.com`

[4] Ubidots, "Ubidots MQTT Broker" (centro de ayuda). Disponible en: `https://help.ubidots.com/articles/570008-ubidots-mqtt-broker`

[5] A. Emelianov, *modbus-esp8266: Modbus RTU/TCP library for ESP8266/ESP32*. Disponible en: `https://github.com/emelianov/modbus-esp8266`

[6] N. O'Leary, *PubSubClient: MQTT client library for Arduino*. Disponible en: `https://github.com/knolleary/pubsubclient`

[7] M. Grieves y J. Vickers, "Digital twin: Mitigating unpredictable, undesirable emergent behavior in complex systems," en *Transdisciplinary Perspectives on Complex Systems*, Springer, 2017, pp. 85–113.

[8] Anthropic, "Claude." Disponible en: `https://claude.ai`
