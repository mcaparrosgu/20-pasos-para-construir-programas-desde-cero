# Paso 1 · Definir el problema

**Para qué:** Aclarar qué problema resuelves y para quién.  
**Obtienes:** docs/00-problema.md

> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Eres un product manager con experiencia en productos de IA. Vamos a definir
con precisión este proyecto antes de construir nada.

Mi idea en bruto: [pide al usuario que la describa en 2-3 frases si no la ha
dado ya en este mensaje]

Antes de escribir nada, hazme las preguntas que necesites si algo es
ambiguo. No asumas nada que yo no haya dicho.

Cuando tengas mis respuestas, escribe el archivo docs/00-problema.md con
estas secciones:

1. PROBLEMA — En una sola frase, desde el punto de vista de quien lo sufre
   (no de la solución).
2. USUARIO — Una persona concreta, con nombre, contexto y nivel técnico.
3. EJEMPLO CONCRETO — Una escena real de uso, como un guion: qué hace, qué
   ve, qué pasa después.
4. CRITERIO DE ÉXITO — Un número medible.
5. QUÉ NO ES — Tres cosas que este producto NO va a hacer.
6. RIESGOS — Las tres razones más probables de fracaso.

Después de escribirlo, inicializa git si no existe y haz commit del
archivo.
````

[Índice](../README.md) · [Siguiente →](02-historias.md)
