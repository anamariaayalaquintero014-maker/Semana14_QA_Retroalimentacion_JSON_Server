# Comparacion antes y despues

Usa este documento para demostrar que aplicaste mejoras reales. Cada cambio debe tener evidencia.

| Mejora aplicada | Problema inicial                              | Evidencia antes                          | Correccion realizada                                          | Evidencia despues                          | Como comprobaste que funciono                           |
| --------------- | --------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------- |
| Mejora 1        | La tabla no se actualizaba después de guardar | formularo_correcto.png                   | Se llamó función de recarga tras POST en app.js               | mejora_formulario.png                      | Guardé un visitante y apareció en la tabla sin recargar |
| Mejora 2        | Teléfono sin label                            | completar_retroalimentacion_terminal.png | Se añadió <label for="telefono"> en el formulario             | se_completó_retroalimentacion_terminal.png | El campo quedó asociado correctamente al label          |
| Mejora 3        | Validación de teléfono débil                  | completar_retroalimentacion_terminal.png | Se ajustó regex para exigir 10 dígitos                        | se_completó_retroalimentacion_terminal.png | Probé números cortos y fueron rechazados                |
| Mejora 4        | Falta de foco visible en accesibilidad        | completar_retroalimentacion_terminal.png | Se reemplazó eliminación de outline por estilo visible en CSS | se_completó_retroalimentacion_terminal.png | Navegué con teclado y el foco se ve claramente          |

## Evidencia de consola

Incluye una captura en:

```text
evidencias/consola/
```

Explica aqui que muestra la consola:

- Antes de corregir: falla_al_eliminar_registro_consola.png y falla_al_eliminar_registro.png
- Despues de corregir: eliminar_registro_correcto.png

## Evidencia de JSON Server

Incluye una captura en:

```text
evidencias/json-server/
```

Explica que datos se guardaron correctamente:

- Registro de prueba usado: json_server_agregado.png
- URL revisada: http://localhost:3001/visitantes
- Resultado observado: se guardó correctamente
