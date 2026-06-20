# Registro de bugs priorizado

Completa esta tabla durante la revision del proyecto. Registra minimo 6 hallazgos y corrige minimo 4.

## Escala de prioridad

| Prioridad | Significado                                                            |
| --------- | ---------------------------------------------------------------------- |
| Alta      | Impide que una funcion importante trabaje correctamente o afecta datos |
| Media     | Afecta usabilidad, accesibilidad, claridad o experiencia del usuario   |
| Baja      | Es una mejora visual, organizativa o de detalle                        |

## Tabla de bugs

| ID      | Titulo del bug                                | Area                    | Prioridad | Pasos para reproducir                                    | Resultado esperado                                       | Resultado obtenido                                           | Evidencia                      | Correccion aplicada                                                                                 | Estado    |
| ------- | --------------------------------------------- | ----------------------- | --------- | -------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------ | --------------------------------------------------------------------------------------------------- | --------- |
| BUG-001 | No se puede borrar un registro guardado       | JavaScript / Datos      | Alta      | Guardar un visitante y luego presionar el botón eliminar | El registro debe eliminarse de la tabla y de JSON Server | El registro permanece en la tabla y en la base de datos      | falla_al_eliminar_registro.png | Revisar función DELETE en api.js y asegurar que se llama fetch con método DELETE y recarga de tabla | Corregido |
| BUG-002 | La tabla no se actualizaba después de guardar | JavaScript / Datos      | Alta      | Completar formulario válido y presionar Guardar          | El nuevo visitante aparece en la tabla                   | El registro se guarda en JSON Server pero la tabla no cambia | no_se_actualizó_la_tabla.png   | Se llamó función de recarga tras POST                                                               | Corregido |
| BUG-003 | Validación de correo insuficiente             | Formulario / Validación | Alta      | Ingresar correo sin “@” y guardar                        | El sistema debe rechazarlo                               | El registro se guarda con correo inválido                    | no_rechazó_correo.png          | Se agregó regex más estricta en validation.js                                                       | Corregido |
| BUG-004 | Teléfono sin label y validación débil         | Formulario / Validación | Media     | Ingresar número corto y guardar                          | El sistema debe mostrar error y tener label asociado     | El registro se guarda con teléfono incompleto y sin label    | no_rechazó_telefono.png        | Se añadió <label for="telefono"> y regex de 10 dígitos                                              | Corregido |
| BUG-005 | Comentario vacío se guardaba                  | Formulario / Validación | Media     | Dejar comentario vacío y guardar                         | El sistema debe pedir más información                    | El registro se guarda sin comentario                         | validacion_minima.png          | Se implementó validación de longitud mínima                                                         | Corregido |
| BUG-006 | Falta de foco visible en accesibilidad        | CSS / Accesibilidad     | Baja      | Navegar con teclado por botones y campos                 | El foco debe ser visible                                 | El outline se eliminaba sin reemplazo                        | outline.png                    | Se añadió estilo de foco visible en CSS                                                             | Corregido |

## Ejemplo de redaccion

| ID          | Titulo del bug                                           | Area               | Prioridad | Pasos para reproducir                                                   | Resultado esperado                                          | Resultado obtenido                                                           | Evidencia                               | Correccion aplicada                                                  | Estado    |
| ----------- | -------------------------------------------------------- | ------------------ | --------- | ----------------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------- | --------- |
| BUG-EJEMPLO | La tabla no se actualiza despues de guardar un visitante | JavaScript / Datos | Alta      | Completar el formulario con datos validos y presionar Guardar visitante | El nuevo visitante debe aparecer inmediatamente en la tabla | El registro se guarda en JSON Server, pero la tabla no cambia hasta recargar | evidencias/antes/tabla-no-actualiza.png | Se llamo de nuevo la funcion de carga de visitantes despues del POST | Corregido |
