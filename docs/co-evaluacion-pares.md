# Coevaluacion entre pares

Completa este formato cuando revises el proyecto de un companero o equipo.

## Datos generales

- Nombre de quien revisa: Ana
- Nombre del companero o equipo revisado: Ana y Melissa
- Fecha:19/06/2026
- Proyecto revisado: Semana14_QA_Retroalimentacion_JSON_Server

## Revision tecnica

| Criterio                                              | Observacion                                                        |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| El proyecto ejecuta correctamente con `npm run start` | Se abre con Vite y JSON Server en paralelo sin errores.            |
| JSON Server funciona y muestra datos en `/visitantes` | Los registros se guardan y se consultan en db.json.                |
| El formulario valida datos obligatorios               | Nombre, correo, teléfono y comentario tienen validaciones activas. |
| La tabla muestra registros correctamente              | Se recarga automáticamente después de guardar o modificar.         |
| El sitio es claro para un usuario nuevo               | Botones y mensajes son comprensibles, interfaz sencilla.           |
| La vista movil es usable                              | Funciona                                                           |
| La consola no muestra errores criticos                | Revisión con npm run check dio 23/23 sin fallos.                   |
| El codigo esta organizado                             | Archivos separados en src/js, src/css, y documentación en docs/.   |

## Fortalezas encontradas

Escribe minimo dos aspectos positivos del proyecto:

1. El proyecto cumple con validaciones completas y guarda datos en JSON Server.
2. La estructura semántica y accesible del HTML (uso de alt, main, section) está bien aplicada.

## Bugs o mejoras recomendadas

| ID sugerido | Observacion                                              | Prioridad | Evidencia o pasos para reproducir                                     |
| ----------- | -------------------------------------------------------- | --------- | --------------------------------------------------------------------- |
| PAR-001     | No se puede eliminar un registro guardado desde la tabla | Alta      | Guardar un visitante y presionar eliminar → el registro no desaparece |
| PAR-002     | Contraste bajo en algunos textos en vista móvil          | Media     | Abrir sitio en celular → textos poco legibles                         |
| PAR-003     | Falta confirmación al eliminar registros                 | Media     | Presionar eliminar → se borra sin aviso ni confirmación               |

## Retroalimentacion escrita

Redacta un parrafo respetuoso y tecnico:

> El proyecto está bien encaminado y cumple con la mayoría de requisitos. Se nota que se aplicaron validaciones y organización del código. Solo faltan pequeños ajustes en accesibilidad y en la gestión de registros para que la experiencia sea más completa.

## Compromiso de mejora del equipo revisado

Despues de recibir la retroalimentacion, escribe que cambios decidiste aplicar:

1. Asociar correctamente el label del campo teléfono.
2. Ajustar la validación del teléfono para exigir longitud adecuada.
3. Revisar accesibilidad y mantener un foco visible en los elementos interactivos.
