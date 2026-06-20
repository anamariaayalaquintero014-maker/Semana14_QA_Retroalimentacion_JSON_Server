# Plan de mejora final

Un plan de mejora organiza los cambios que aun se podrian aplicar en una siguiente version del proyecto.

## Mejoras pendientes

| ID      | Mejora propuesta                      | Por que es importante                       | Prioridad | Como se podria implementar                                | Tiempo estimado |
| ------- | ------------------------------------- | ------------------------------------------- | --------- | --------------------------------------------------------- | --------------- |
| MEJ-001 | Permitir eliminar registros guardados | Evita acumulación de datos y mejora control | Alta      | Revisar función DELETE en api.js y recargar tabla         | 1 día           |
| MEJ-002 | Confirmación al eliminar registros    | Evita borrar datos por error                | Media     | Integrar SweetAlert2 para mostrar mensaje de confirmación | 1 día           |
| MEJ-003 | Mejorar contraste en vista móvil      | Asegura legibilidad en pantallas pequeñas   | Media     | Ajustar colores y tipografía en styles.css                | 1 día           |
| MEJ-004 | Optimizar mensajes de error           | Ayuda al usuario a entender qué corregir    | Baja      | Revisar textos en validaciones y hacerlos más claros      | 1 día           |

## Reflexion individual o grupal

Responde:

1. Que aprendiste al revisar bugs?
   Aprendí que revisar bugs ayuda a ver detalles que antes pasaban desapercibidos.

2. Que aprendiste al recibir retroalimentacion?
   La retroalimentación me mostró puntos que otros notan y que yo no había visto.

3. Que mejora fue mas importante para el usuario?
   La mejora más importante para el usuario fue el tener comentarios mas entendibles y más visibles al completar la tabla de registros

4. Que harias diferente si tuvieras una semana mas?
   Si tuviera una semana más, trabajaría en mejorar la experiencia móvil y los mensajes de error.

5. Como esta actividad te ayuda a entregar proyectos mas profesionales?
   Esta actividad me ayuda a entregar proyectos más profesionales porque combina código, pruebas y documentación de forma completa, me parecen actividades muy ricas en información y aprendizaje para nosotros como estudiantes.

PREGUNTAS README

1. **¿Cuál fue el error más importante que encontraste?**  
   El error más importante fue que no se podía borrar un registro guardado.

2. **¿Cómo comprobaste que era un error real?**  
   Guardé un visitante y al presionar eliminar el registro seguía apareciendo en la tabla y en el archivo `db.json`.

3. **¿Qué cambio aplicaste para corregirlo?**  
   Revisé la función DELETE en `api.js` y añadí la recarga de la tabla después de eliminar.

4. **¿Cómo sabes que la corrección funcionó?**  
   Porque después de aplicar el cambio, al eliminar un registro ya desaparece de la tabla y del archivo `db.json`.

5. **¿Qué recomendación recibiste de tu compañero?**  
   Me recomendó mejorar la accesibilidad, en especial mantener un foco visible al usar el teclado.

6. **¿Qué mejora dejarías para una siguiente versión?**  
   Dejaría la confirmación al eliminar registros, para evitar borrar datos por error.

7. **¿Qué aprendiste sobre usabilidad, accesibilidad y QA?**  
   Aprendí que la usabilidad y la accesibilidad hacen que el sistema sea más fácil de usar para todos, y que el proceso de QA ayuda a encontrar y corregir detalles que mejoran mucho la calidad del proyecto.
