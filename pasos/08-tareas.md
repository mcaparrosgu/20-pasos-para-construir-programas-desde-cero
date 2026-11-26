# Paso 8 · Trocear en tareas

**Para qué:** Convertir el plan en tareas pequeñas y comprobables.  
**Obtienes:** docs/07-tareas.md

> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/04-spec.md, docs/05-plan-tecnico.md, docs/06-ia.md y
docs/03-legal.md. Escribe
docs/07-tareas.md con la lista de tareas de implementación.

Reglas:
- Cada tarea debe poder implementarse Y comprobarse de forma aislada.
- Cada tarea debe caber en menos de una hora.
- Nada de "implementar autenticación". Trocéalo en acciones concretas y
  verificables.
- Ordénalas por dependencia. Numéralas T01, T02, T03...

Para cada tarea:
- Título (una acción concreta, empezando por verbo)
- Qué archivos toca
- CÓMO COMPRUEBO QUE ESTÁ BIEN — un paso concreto que yo, sin saber
  programar, pueda hacer para verificarlo con mis propios ojos
- De qué tareas depende
- Una casilla [ ] para marcarla como hecha

Las obligaciones legales de docs/03-legal.md también se trocean en tareas.
Nada de una tarea única llamada "cumplir la normativa": cada aviso, cada
consentimiento, cada plazo de conservación y cada registro es su propia
tarea, con su forma concreta de comprobarlo.

Si aplican, cada una de estas es SU PROPIA tarea: estados 404, 500, vacío y
cargando; registro, verificación de email, restablecer contraseña y borrar
cuenta y datos; comprobación de permisos en cada endpoint; favicon e imagen
para compartir (OG); sitemap, robots.txt y datos estructurados; aviso de
cookies; páginas de privacidad y términos; y el README.

Agrupa en HITOS, y define cada hito de forma que al terminarlo yo pueda
ver algo funcionando en pantalla.

Al terminar, recuérdame usar el prompt de bitácora (pasos/bitacora.md): aquí se cierra la fase de
planificación y es el mejor momento para dejar por escrito qué se descartó.
````

[← Anterior](07-papel-de-la-ia.md) · [Índice](../README.md) · [Siguiente →](09-preparar-el-proyecto.md)
