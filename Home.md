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
<li>Descripción del problema</li>
<li>Diseño de la lógica</li>
<li>Implementación en CODESYS</li>
<li>Implementación en OpenPLC</li>
<li>Pruebas y resultados</li>
<li>Videos de demostración</li>
<li>Conclusiones</li>
<li>Uso de herramientas de apoyo</li>
<li>Referencias</li>
</ol>
<hr>
<h2>1. Descripción del problema</h2>
<p>Se necesita automatizar el monitoreo del nivel de un tanque de líquido químico para evitar derrames y desperdicio de líquido. El tanque tiene tres sensores de nivel y cinco lámparas indicadoras:</p>

Sensor | Posición | Entrega 1 cuando...
-- | -- | --
B1 | Fondo del tanque | Detecta líquido (el tanque no está vacío)
B2 | Nivel mínimo | Detecta líquido (se alcanzó el nivel mínimo)
B3 | Desborde | Detecta líquido (el tanque está por desbordarse)


<p><em>[Insertar aquí: una captura de una prueba normal (por ejemplo la fila 3, con H1 encendida) y una de error (por ejemplo la fila 5, con H5 encendida)]</em></p>
<hr>
<h2>6. Videos de demostración</h2>
<p>Direcciones de los videos (se escriben como texto para copiarlas):</p>
<ul>
<li><strong>Demostración en CODESYS:</strong> <code>https://youtu.be/ThIX0QsN8Qc</code></li>
<li><strong>Demostración en OpenPLC:</strong> <code>https://youtu.be/Uey78j3bVbQ</code></li>
</ul>
<p>El video completo también se entrega en la actividad de Teams.</p>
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
<p>Durante el desarrollo de este proyecto utilicé Claude, un asistente de inteligencia artificial de Anthropic (referencia 6), como guía para aprender a usar herramientas que no conocía, como CODESYS y OpenPLC Editor (por ejemplo, para orientarme en sus menús y en cómo crear el proyecto, el ladder y la visualización). El montaje, las pruebas y la validación de cada parte los realicé yo en mi computador y con mi equipo.</p>
<hr>
<h2>9. Referencias</h2>
<p>Formato IEEE. <strong>Revisar cada referencia antes de entregar.</strong></p>
<p>[1] IEC, <em>Programmable controllers – Part 3: Programming languages</em>, IEC 61131-3, 2013.</p>
<p>[2] T. R. Alves, M. Buratto, F. M. de Souza and T. V. Rodrigues, "OpenPLC: An open source alternative to automation," in <em>Proc. IEEE Global Humanitarian Technology Conf. (GHTC 2014)</em>, 2014, pp. 585–589.</p>
<p>[3] M. Karnaugh, "The map method for synthesis of combinational logic circuits," <em>Trans. AIEE, Part I: Commun. Electron.</em>, vol. 72, no. 5, pp. 593–599, Nov. 1953.</p>
<p>[4] CODESYS Group, "CODESYS Development System." [Online]. Available: <code>https://www.codesys.com</code></p>
<p>[5] "OpenPLC Project." [Online]. Available: <code>https://openplcproject.com</code></p>
<p>[6] Anthropic, "Claude." [Online]. Available: <code>https://claude.ai</code></p>
<p>[7] [completar: agregar 2 o 3 fuentes recientes (de los últimos 5 años) sobre IIoT o automatización con PLC abiertos].</p></body></html><!--EndFragment-->
</body>
</html>