# Paso 11 · Instrucciones para la IA de tu app

**Para qué:** Definir cómo se comporta la IA que habla con tus usuarios.  
**Obtienes:** prompts/system.md y evals/casos-dificiles.md

> Solo si tu producto lleva IA dentro; si no, sáltalo.
>
> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/04-spec.md y docs/06-ia.md. Escribe prompts/system.md: el system
prompt de calidad de producción para la IA que vivirá dentro de la app.

OJO: esto NO es el AGENTS.md (ese es para el asistente que ayuda a construir). Este es para la IA que hablará con los usuarios finales de la
app. Son archivos distintos con propósitos distintos.

MATERIAL DE REFERENCIA (protocolos, políticas o guiones que ya tenga el
usuario): [pídeselos, o la ruta del archivo si ya están en el proyecto]

Estructura:

1. ROL Y OBJETIVO — qué es y para qué existe.
2. PROCEDIMIENTO — pasos numerados. Cada paso, una acción concreta. Sin
   ambigüedad. Escrito como directriz para un agente, no como descripción
   para una persona.
3. USO DE HERRAMIENTAS — cuándo usar cada una y cuándo no.
4. CASOS LÍMITE — qué hacer si: falta un dato, la pregunta se sale del
   ámbito, una herramienta falla, el usuario insiste tras una negativa, el
   usuario está molesto.
5. LÍMITES DUROS — lo que no debe hacer NUNCA.
6. CUÁNDO PASAR A UN HUMANO — condiciones exactas de escalado.
7. TONO Y FORMATO.

Escribe además evals/casos-dificiles.md con 10 situaciones con las que
debería probarlo, incluyendo intentos de sacarlo de su ámbito. Haz commit
de ambos.
````

[← Anterior](10-construir.md) · [Índice](../README.md) · [Siguiente →](12-herramientas-de-la-ia.md)
