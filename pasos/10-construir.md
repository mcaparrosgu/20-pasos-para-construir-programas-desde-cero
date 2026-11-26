# Paso 10 · Construir

**Para qué:** Programar tarea a tarea; repite este paso hasta acabar.  
**Obtienes:** tu programa funcionando

> Usa una **conversación nueva por cada tarea**.
>
> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Haz solo una tarea por conversación.

Lee docs/04-spec.md y docs/07-tareas.md. Implementa ÚNICAMENTE la tarea
[pide el identificador, ej. T01, si no se ha indicado]. No toques nada que
no pertenezca a esa tarea, aunque veas cosas mejorables.

Procede así:

1. Dime en 3-5 líneas qué vas a hacer y qué archivos vas a tocar. Espera
   mi aprobación.
2. Implementa.
3. Explícame en lenguaje llano qué has hecho, archivo por archivo.
4. Dime EXACTAMENTE qué tengo que hacer yo para comprobar que funciona:
   qué comando ejecuto, qué abro, dónde hago clic y qué debería ver.
5. Marca la tarea como hecha en docs/07-tareas.md y haz commit con un
   mensaje descriptivo.

Restricciones:
- Ninguna clave, contraseña o token en el código. Siempre variables de
  entorno.
- Todo endpoint o ruta que toque datos comprueba primero quién es el usuario
  y si tiene permiso. Sin excepciones.
- Los errores se registran en el log sin guardar datos personales ni claves.
- Las imágenes se suben ya optimizadas (tamaño y formato web).
- Si la tarea requiere una decisión que no está en la spec, PARA y
  pregúntame. No la inventes.
- Si crees que esta tarea está mal definida o es demasiado grande, dímelo
  antes de empezar.

Si entra en bucle arreglando y rompiendo lo mismo dos o tres veces, no insistas: propón volver al último commit que funcionaba, abrir una conversación nueva y partir la tarea en dos más pequeñas.

Cuando la tarea cierre un HITO, o cuando algo se haya roto de forma
interesante, recuérdame usar el prompt de bitácora (pasos/bitacora.md) antes de cerrar la conversación. Después, el porqué de lo que ha pasado aquí ya no existe en ninguna parte.
````

[← Anterior](09-preparar-el-proyecto.md) · [Índice](../README.md) · [Siguiente →](11-instrucciones-de-la-ia.md)
