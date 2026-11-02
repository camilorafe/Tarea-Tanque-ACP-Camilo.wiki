# Guion de sustentación (5 minutos) – 3 de noviembre de 2026

## Antes de entrar (10 min)

1. Abrir Ubidots con el dashboard "Gemelo digital tanque ACP" en una pestaña.
2. `python emulador\esp32_sim.py` (con el token en `config.json`). Verificar "Ubidots OK" en la barra inferior.
3. SysTray → **Start PLC** de CODESYS Control Win V3. Abrir el proyecto, *Login*, *Start*. El esclavo `ESP32_Tanque` en verde.
4. Abrir `HMI_Tanque` en modo online. Dejar las tres ventanas visibles (panel, HMI, Ubidots).

## Minuto 0–1: qué es y qué cambió respecto a RA2.3

- "En RA2.3 el montaje físico y la HMI estaban desconectados. El gemelo los une: el tanque físico se refleja en CODESYS y en la nube, y desde la nube puedo cambiar el estado del tanque."
- Mostrar la figura de arquitectura: físico → ESP32 (Modbus TCP server + MQTT) → CODESYS (Modbus master, ladder + HMI) y Ubidots arriba.
- "El ladder no cambió. Añadí un maestro Modbus en CODESYS y mapeé las variables que ya existían."

## Minuto 1–2: lazo físico → virtual → físico

- Pulsar **B1** en el panel. Señalar: en CODESYS `B1_Vacio` pasa a TRUE, la HMI enciende H2 y pinta el primer nivel, y el LED H2 del panel se enciende "porque la coil volvió por Modbus".
- Pulsar **B2**: H1 correcto. Pulsar **B3**: H3 muy alto.
- Soltar **B1** dejando B2 y B3: H5 error. "Combinación imposible, un sensor dañado."

## Minuto 2–3: publicación en Ubidots

- Cambiar a Ubidots: el widget de tanque, los indicadores h1..h5 y el estado cambian con cada pulsación. "El ESP32 publica solo cuando algo cambia y un latido cada 30 s para respetar la cuota STEM."

## Minuto 3–4: modificar el tanque desde la nube

- Switch **modo_remoto** → ON. En el panel aparece "Sensores: REMOTO".
- Slider **nivel_cmd** → 2. "La orden llega por MQTT al ESP32, CODESYS la lee como sensores, su ladder enciende H1, la HMI lo muestra y la coil vuelve al ESP32: LED H1 y `estado = 2` en Ubidots."
- Switch **b1_cmd** → OFF: H5 error en todo el sistema.
- modo_remoto → OFF: vuelve a obedecer a los interruptores.

## Minuto 4–5: validación y cierre

- Mostrar la tabla P1 (8/8 correctas por Modbus) y P3: "si detengo CODESYS, a los 3 s el ESP32 asume la lógica local; los LEDs nunca quedan congelados." (Opcional en vivo: *Stop* en CODESYS, cambiar un interruptor y esperar 3 s.)
- Cierre: "El contrato fue el mapa Modbus. Con él el emulador y el ESP32 real son intercambiables: con la placa solo cambia la IP en CODESYS."

## Plan B si algo falla

| Falla | Acción |
|---|---|
| Esclavo en rojo en CODESYS | Verificar que el emulador esté corriendo y la IP/puerto; permitir `python.exe` en el firewall; comprobar que no está en modo Simulación |
| "Demo mode expired" en Control Win | SysTray → Stop PLC → Start PLC, Login de nuevo (demo de 2 h) |
| Sin internet para Ubidots | Mostrar el lazo físico ↔ CODESYS y usar el botón *Enviar mandos* de la HMI para el modo remoto; mostrar capturas del dashboard |
| CODESYS no arranca | Mostrar `pruebas/test_gemelo.py` en vivo: hace de PLC y valida las 8 combinaciones por Modbus |
