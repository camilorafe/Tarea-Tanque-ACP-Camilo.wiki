<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Monitoreo del nivel de un tanque de líquido químico con PLC</h1>
<p><strong>Autor:</strong> Camilo Ramírez Fernández
<strong>Universidad:</strong> Universidad de La Sabana
<strong>Curso:</strong> Automatización y Control de Procesos
<strong>Herramientas:</strong> CODESYS (simulación y HMI) y OpenPLC (validación con hardware)</p>
<hr>
<h2>Contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#1-descripci%C3%B3n-del-problema">Descripción del problema</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#2-dise%C3%B1o-de-la-l%C3%B3gica">Diseño de la lógica</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#3-implementaci%C3%B3n-en-codesys">Implementación en CODESYS</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#4-implementaci%C3%B3n-en-openplc">Implementación en OpenPLC</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#5-pruebas-y-resultados">Pruebas y resultados</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#6-videos-de-demostraci%C3%B3n">Videos de demostración</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#7-conclusiones">Conclusiones</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#8-uso-de-herramientas-de-apoyo">Uso de herramientas de apoyo</a></li>
<li><a href="https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#9-referencias">Referencias</a></li>
</ol>
<hr>
<h2>1. Descripción del problema</h2>
<p>Se necesita automatizar el monitoreo del nivel de un tanque de líquido químico para evitar derrames y desperdicio de líquido. El tanque tiene tres sensores de nivel y cinco lámparas indicadoras:</p>

Sensor | Posición | Entrega 1 cuando...
-- | -- | --
B1 | Fondo del tanque | Detecta líquido (el tanque no está vacío)
B2 | Nivel mínimo | Detecta líquido (se alcanzó el nivel mínimo)
B3 | Desborde | Detecta líquido (el tanque está por desbordarse)


<blockquote>
<p>Imágenes sugeridas: una prueba normal (por ejemplo la fila 3, con H1 encendida) y una de error (por ejemplo la fila 5, con H5 encendida).</p>
</blockquote>
<hr>
<h2>6. Videos de demostración</h2>
<p><strong>Demostración en CODESYS:</strong></p>
<p><a href="https://youtu.be/ThIX0QsN8Qc"><img src="https://img.youtube.com/vi/ThIX0QsN8Qc/0.jpg" alt="Demostración en CODESYS"></a></p>
<p>Enlace directo: https://youtu.be/ThIX0QsN8Qc</p>
<p><strong>Demostración en OpenPLC:</strong></p>
<p><a href="https://youtu.be/Uey78j3bVbQ"><img src="https://img.youtube.com/vi/Uey78j3bVbQ/0.jpg" alt="Demostración en OpenPLC"></a></p>
<p>Enlace directo: https://youtu.be/Uey78j3bVbQ</p>
<p><strong>Video completo (CODESYS y OpenPLC con hardware):</strong> [completar: enlace de YouTube o indicar que está en la entrega de Teams]</p>
<hr>
<h2>7. Conclusiones</h2>
<ul>
<li>La lógica combinacional resuelve el monitoreo con tres sensores y cinco lámparas. Cada estado válido enciende una sola lámpara, y las combinaciones que no tienen sentido físico se detectan como error.</li>
<li>El mapa de Karnaugh solo fue necesario para la salida de error. Las otras cuatro salidas corresponden a una única fila de la tabla de verdad y no se pueden simplificar más.</li>
<li>El mismo diseño funcionó en CODESYS y en OpenPLC. La diferencia fue la implementación del error: con ramas en paralelo en OpenPLC y con contactos negados en serie en CODESYS. Ambas son equivalentes.</li>
<li>Un sistema como este reduce el desperdicio de líquido, porque avisa antes de que el tanque se desborde o se quede vacío, y puede detectar un sensor dañado.</li>
<li>[completar: una o dos frases sobre lo aprendido o las dificultades en el montaje con hardware].</li>
</ul>
<p><strong>Posibles mejoras:</strong> agregar una alarma sonora o parpadeante para H3 y H5, un botón de reinicio de errores, y conectar las válvulas de llenado y vaciado para cerrar el lazo de control.</p>
<hr>
<h2>8. Uso de herramientas de apoyo</h2>
<p>Durante el desarrollo de este proyecto utilicé Claude, un asistente de inteligencia artificial de Anthropic [6], como guía para aprender a usar herramientas que no conocía, como CODESYS y OpenPLC Editor (por ejemplo, para orientarme en sus menús y en cómo crear el proyecto, el ladder y la visualización). El montaje, las pruebas y la validación de cada parte los realicé yo en mi computador y con mi equipo.</p>
<hr>
<h2>9. Referencias</h2>
<p>Formato IEEE. <strong>Revisar cada referencia antes de entregar.</strong></p>
<p>[1] IEC, <em>Programmable controllers – Part 3: Programming languages</em>, IEC 61131-3, 2013.</p>
<p>[2] T. R. Alves, M. Buratto, F. M. de Souza and T. V. Rodrigues, "OpenPLC: An open source alternative to automation," in <em>Proc. IEEE Global Humanitarian Technology Conf. (GHTC 2014)</em>, 2014, pp. 585–589.</p>
<p>[3] M. Karnaugh, "The map method for synthesis of combinational logic circuits," <em>Trans. AIEE, Part I: Commun. Electron.</em>, vol. 72, no. 5, pp. 593–599, Nov. 1953.</p>
<p>[4] CODESYS Group, "CODESYS Development System." [Online]. Available: https://www.codesys.com</p>
<p>[5] "OpenPLC Project." [Online]. Available: https://openplcproject.com</p>
<p>[6] Anthropic, "Claude." [Online]. Available: https://claude.ai</p>
<p>[7] [completar: agregar 2 o 3 fuentes recientes (de los últimos 5 años) sobre IIoT o automatización con PLC abiertos].</p></body></html><!--EndFragment-->
</body>
</html># Monitoreo del nivel de un tanque de líquido químico con PLC

**Autor:** Camilo Ramírez Fernández
**Universidad:** Universidad de La Sabana
**Curso:** Automatización y Control de Procesos
**Herramientas:** CODESYS (simulación y HMI) y OpenPLC (validación con hardware)

---

## Contenido

1. [[Descripción del problema](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#1-descripci%C3%B3n-del-problema)](#1-descripción-del-problema)
2. [[Diseño de la lógica](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#2-dise%C3%B1o-de-la-l%C3%B3gica)](#2-diseño-de-la-lógica)
3. [[Implementación en CODESYS](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#3-implementaci%C3%B3n-en-codesys)](#3-implementación-en-codesys)
4. [[Implementación en OpenPLC](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#4-implementaci%C3%B3n-en-openplc)](#4-implementación-en-openplc)
5. [[Pruebas y resultados](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#5-pruebas-y-resultados)](#5-pruebas-y-resultados)
6. [[Videos de demostración](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#6-videos-de-demostraci%C3%B3n)](#6-videos-de-demostración)
7. [[Conclusiones](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#7-conclusiones)](#7-conclusiones)
8. [[Uso de herramientas de apoyo](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#8-uso-de-herramientas-de-apoyo)](#8-uso-de-herramientas-de-apoyo)
9. [[Referencias](https://claude.ai/chat/d2ed2204-9fa6-416a-be2c-2f02753c6da3#9-referencias)](#9-referencias)

---

## 1. Descripción del problema

Se necesita automatizar el monitoreo del nivel de un tanque de líquido químico para evitar derrames y desperdicio de líquido. El tanque tiene tres sensores de nivel y cinco lámparas indicadoras:

| Sensor | Posición | Entrega 1 cuando... |
|---|---|---|
| B1 | Fondo del tanque | Detecta líquido (el tanque no está vacío) |
| B2 | Nivel mínimo | Detecta líquido (se alcanzó el nivel mínimo) |
| B3 | Desborde | Detecta líquido (el tanque está por desbordarse) |

| Lámpara | Significado |
|---|---|
| H1 | Nivel correcto |
| H2 | Nivel muy bajo |
| H3 | Nivel muy alto |
| H4 | Tanque vacío |
| H5 | Error de sensor |

**Regla de error:** si la combinación de sensores no tiene sentido físico (por ejemplo, el sensor de arriba detecta líquido pero el de abajo no), se asume que hay un sensor dañado y se enciende H5. El caso en que los tres sensores están en 0 **no** se considera error: significa que el tanque está vacío.

Se trata de un control **combinacional**: las salidas dependen solo del estado actual de las entradas, sin memoria ni temporizadores.

---

## 2. Diseño de la lógica

### 2.1 Tabla de verdad

Convención: 1 = el sensor detecta líquido, 0 = no detecta.

| # | B3 | B2 | B1 | Estado del tanque | Lámpara encendida |
|---|----|----|----|-------------------|-------------------|
| 0 | 0 | 0 | 0 | Tanque vacío | H4 |
| 1 | 0 | 0 | 1 | Nivel muy bajo | H2 |
| 2 | 0 | 1 | 0 | Combinación imposible | H5 (error) |
| 3 | 0 | 1 | 1 | Nivel correcto | H1 |
| 4 | 1 | 0 | 0 | Combinación imposible | H5 (error) |
| 5 | 1 | 0 | 1 | Combinación imposible | H5 (error) |
| 6 | 1 | 1 | 0 | Combinación imposible | H5 (error) |
| 7 | 1 | 1 | 1 | Nivel muy alto | H3 |

En cada fila se enciende una sola lámpara.

### 2.2 Mapas de Karnaugh

Para los mapas se usó A = B3, B = B2 y C = B1. Las columnas van en código Gray (00, 01, 11, 10), de modo que entre dos columnas vecinas solo cambia un valor. Los mapas también se verificaron con el simplificador en línea de 32x8.com (opción de 3 variables, SOP).

**H1 (nivel correcto)**

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 0 | **1** | 0 |
| 1 | 0 | 0 | 0 | 0 |

**H2 (nivel muy bajo)**

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | **1** | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 |

**H3 (nivel muy alto)**

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 |

**H4 (tanque vacío)**

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | **1** | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 |

H1, H2, H3 y H4 tienen un solo 1 cada una, por lo que no hay nada que agrupar y la ecuación es la fila completa (un minitérmino).

**H5 (error)**

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | **1** |
| 1 | **1** | **1** | 0 | **1** |

Se forman tres grupos de dos unos:

- **Grupo 1:** los unos de la fila A = 1 en las columnas 00 y 01. Resultado: `B3 · ¬B2`
- **Grupo 2:** los unos de la fila A = 1 en las columnas 00 y 10 (vecinas porque el mapa "da la vuelta" por los bordes). Resultado: `B3 · ¬B1`
- **Grupo 3:** los dos unos de la columna 10 (uno en cada fila). Resultado: `B2 · ¬B1`

### 2.3 Ecuaciones finales

Notación: `·` es AND, `+` es OR y `¬` es NOT.

| Lámpara | Ecuación |
|---|---|
| H1 (correcto) | `¬B3 · B2 · B1` |
| H2 (muy bajo) | `¬B3 · ¬B2 · B1` |
| H3 (muy alto) | `B3 · B2 · B1` |
| H4 (vacío) | `¬B3 · ¬B2 · ¬B1` |
| H5 (error) | `B3·¬B2 + B3·¬B1 + B2·¬B1` |

---

## 3. Implementación en CODESYS

### 3.1 Variables

Todas las variables son de tipo `BOOL` y se declaran en `PLC_PRG`.

| Variable | Tipo de señal | Descripción |
|---|---|---|
| `B1_Vacio` | Entrada | Sensor de fondo |
| `B2_Minimo` | Entrada | Sensor de nivel mínimo |
| `B3_Desborde` | Entrada | Sensor de desborde |
| `H1_Correcto` | Salida | Lámpara de nivel correcto |
| `H2_MuyBajo` | Salida | Lámpara de nivel muy bajo |
| `H3_MuyAlto` | Salida | Lámpara de nivel muy alto |
| `H4_Vacio` | Salida | Lámpara de tanque vacío |
| `H5_Error` | Salida | Lámpara de error de sensor |

### 3.2 Programa en ladder (LD)

Cada renglón (network) controla una lámpara y tiene su comentario en el código. Convención: `] [` es un contacto normalmente abierto y `]/[` es un contacto negado.

```
Renglón 1 (H3): nivel muy alto
--] B3_Desborde [--] B2_Minimo [--] B1_Vacio [--( H3_MuyAlto )

Renglón 2 (H1): nivel correcto
--]/ B3_Desborde [--] B2_Minimo [--] B1_Vacio [--( H1_Correcto )

Renglón 3 (H2): nivel muy bajo
--]/ B3_Desborde [--]/ B2_Minimo [--] B1_Vacio [--( H2_MuyBajo )

Renglón 4 (H4): tanque vacío
--]/ B3_Desborde [--]/ B2_Minimo [--]/ B1_Vacio [--( H4_Vacio )

Renglón 5 (H5): error de sensor
--]/ H1_Correcto [--]/ H2_MuyBajo [--]/ H3_MuyAlto [--]/ H4_Vacio [--( H5_Error )
```

**Nota sobre el renglón 5:** en CODESYS el error se implementó como "ninguna de las otras cuatro lámparas está encendida". Como en cada combinación válida se enciende exactamente una de H1 a H4, esta condición solo se cumple en las combinaciones imposibles, y es equivalente a la ecuación simplificada del mapa de Karnaugh. Por eso el renglón de error va **después** de los otros cuatro, ya que el PLC ejecuta el programa de arriba hacia abajo.

> Imagen sugerida: captura del ladder completo en CODESYS.
> `![Ladder en CODESYS](images/ladder_codesys.png)`

### 3.3 HMI (interfaz humano-máquina)

Se creó una visualización llamada `HMI_Tanque` dentro del mismo proyecto. Contiene:

- **3 interruptores** que simulan los sensores B1, B2 y B3 (cada clic cambia el valor entre 0 y 1).
- **5 lámparas** conectadas a H1 a H5, cada una con su color de encendido para distinguirlas.
- **Etiquetas de texto** junto a cada sensor y cada lámpara.
- **Un tanque** con tres niveles de líquido que aparecen y desaparecen según el estado de los sensores B1, B2 y B3.

Cada elemento está conectado a su variable del programa mediante la propiedad *Variable* (interruptores y lámparas) o *Invisible* (niveles del líquido).

> `![HMI en CODESYS](images/hmi_codesys.png)`

### 3.4 Simulación

Se usó el modo de simulación de CODESYS (*En línea > Simulación*), con el controlador `CODESYS Control Win V3 x64`. La tarea cíclica `MainTask` llama a `PLC_PRG`. El programa compiló con 0 errores y 0 advertencias.

---

## 4. Implementación en OpenPLC

### 4.1 Variables y direcciones

Se declararon las mismas ocho variables `BOOL` en el proyecto de OpenPLC Editor.

| Variable | Dirección | Conexión física |
|---|---|---|
| `B1_Vacio` | `%IX0.0` | [completar: pin / componente] |
| `B2_Minimo` | `%IX0.1` | [completar] |
| `B3_Desborde` | `%IX0.2` | [completar] |
| `H1_Correcto` | `%QX0.0` | [completar] |
| `H2_MuyBajo` | `%QX0.1` | [completar] |
| `H3_MuyAlto` | `%QX0.2` | [completar] |
| `H4_Vacio` | `%QX0.3` | [completar] |
| `H5_Error` | `%QX0.4` | [completar] |

> Las direcciones y los pines dependen de la tarjeta usada. Ajustar esta tabla a las direcciones reales del montaje.

### 4.2 Programa en ladder

El programa usa los mismos cinco renglones. Los renglones de H1 a H4 son idénticos a los de CODESYS. En OpenPLC el renglón de **error (H5)** se implementó con **tres ramas en paralelo**, que corresponden a los tres grupos del mapa de Karnaugh:

```
        +--] B3_Desborde [--]/ B2_Minimo [--+
        |                                    |
--------+--] B3_Desborde [--]/ B1_Vacio  [--+--( H5_Error )
        |                                    |
        +--] B2_Minimo   [--]/ B1_Vacio  [--+
```

Es decir: `(B3 y no B2) o (B3 y no B1) o (B2 y no B1)`.

> `![Ladder en OpenPLC](images/ladder_openplc.png)`

### 4.3 Validación en el simulador

El programa se compiló sin errores para el destino *OpenPLC Simulator* y se probó con el depurador: los contactos y bobinas cambian de color según su valor, y las variables se pueden forzar a TRUE o FALSE para recorrer las combinaciones.

### 4.4 Montaje con hardware real

**Equipo usado:** [completar: Arduino / ESP32 / Raspberry Pi / equipo del laboratorio]

**Componentes:**

| Cantidad | Componente | Función |
|---|---|---|
| 3 | [completar: interruptores / pulsadores] | Simulan los sensores B1, B2 y B3 |
| 5 | [completar: LEDs de colores] | Lámparas H1 a H5 |
| 5 | [completar: resistencias] | Limitan la corriente de los LEDs |

**Esquema de conexiones:**

> `![Esquema de conexiones](images/esquema_hardware.png)`

**Cómo funciona el montaje:** [completar: describir en 2 o 3 frases cómo se conectan las entradas y salidas, por ejemplo si los interruptores usan resistencia pull-down o pull-up].

---

## 5. Pruebas y resultados

Se recorrieron las 8 combinaciones posibles de sensores. En todas se encendió una sola lámpara, la esperada.

| # | B3 | B2 | B1 | Lámpara esperada | CODESYS (HMI) | OpenPLC (simulador) | Hardware |
|---|----|----|----|------------------|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | H4 (vacío) | ✅ | ✅ | [completar] |
| 1 | 0 | 0 | 1 | H2 (muy bajo) | ✅ | ✅ | [completar] |
| 2 | 0 | 1 | 0 | H5 (error) | ✅ | ✅ | [completar] |
| 3 | 0 | 1 | 1 | H1 (correcto) | ✅ | ✅ | [completar] |
| 4 | 1 | 0 | 0 | H5 (error) | ✅ | ✅ | [completar] |
| 5 | 1 | 0 | 1 | H5 (error) | ✅ | ✅ | [completar] |
| 6 | 1 | 1 | 0 | H5 (error) | ✅ | ✅ | [completar] |
| 7 | 1 | 1 | 1 | H3 (muy alto) | ✅ | ✅ | [completar] |

> Imágenes sugeridas: una prueba normal (por ejemplo la fila 3, con H1 encendida) y una de error (por ejemplo la fila 5, con H5 encendida).

---

## 6. Videos de demostración

**Demostración en CODESYS:**

[![Demostración en CODESYS](https://img.youtube.com/vi/ThIX0QsN8Qc/0.jpg)](https://youtu.be/ThIX0QsN8Qc)

Enlace directo: https://youtu.be/ThIX0QsN8Qc

**Demostración en OpenPLC:**

[![Demostración en OpenPLC](https://img.youtube.com/vi/Uey78j3bVbQ/0.jpg)](https://youtu.be/Uey78j3bVbQ)

Enlace directo: https://youtu.be/Uey78j3bVbQ

**Video completo (CODESYS y OpenPLC con hardware):** [completar: enlace de YouTube o indicar que está en la entrega de Teams]

---

## 7. Conclusiones

- La lógica combinacional resuelve el monitoreo con tres sensores y cinco lámparas. Cada estado válido enciende una sola lámpara, y las combinaciones que no tienen sentido físico se detectan como error.
- El mapa de Karnaugh solo fue necesario para la salida de error. Las otras cuatro salidas corresponden a una única fila de la tabla de verdad y no se pueden simplificar más.
- El mismo diseño funcionó en CODESYS y en OpenPLC. La diferencia fue la implementación del error: con ramas en paralelo en OpenPLC y con contactos negados en serie en CODESYS. Ambas son equivalentes.
- Un sistema como este reduce el desperdicio de líquido, porque avisa antes de que el tanque se desborde o se quede vacío, y puede detectar un sensor dañado.
- [completar: una o dos frases sobre lo aprendido o las dificultades en el montaje con hardware].

**Posibles mejoras:** agregar una alarma sonora o parpadeante para H3 y H5, un botón de reinicio de errores, y conectar las válvulas de llenado y vaciado para cerrar el lazo de control.

---

## 8. Uso de herramientas de apoyo

Durante el desarrollo de este proyecto utilicé Claude, un asistente de inteligencia artificial de Anthropic [6], como guía para aprender a usar herramientas que no conocía, como CODESYS y OpenPLC Editor (por ejemplo, para orientarme en sus menús y en cómo crear el proyecto, el ladder y la visualización). El montaje, las pruebas y la validación de cada parte los realicé yo en mi computador y con mi equipo.

---

## 9. Referencias

Formato IEEE. **Revisar cada referencia antes de entregar.**

[1] IEC, *Programmable controllers – Part 3: Programming languages*, IEC 61131-3, 2013.

[2] T. R. Alves, M. Buratto, F. M. de Souza and T. V. Rodrigues, "OpenPLC: An open source alternative to automation," in *Proc. IEEE Global Humanitarian Technology Conf. (GHTC 2014)*, 2014, pp. 585–589.

[3] M. Karnaugh, "The map method for synthesis of combinational logic circuits," *Trans. AIEE, Part I: Commun. Electron.*, vol. 72, no. 5, pp. 593–599, Nov. 1953.

[4] CODESYS Group, "CODESYS Development System." [Online]. Available: https://www.codesys.com

[5] "OpenPLC Project." [Online]. Available: https://openplcproject.com

[6] Anthropic, "Claude." [Online]. Available: https://claude.ai

[7] [completar: agregar 2 o 3 fuentes recientes (de los últimos 5 años) sobre IIoT o automatización con PLC abiertos].
