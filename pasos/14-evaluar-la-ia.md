# Paso 14 · Evaluar la IA

**Para qué:** Medir la calidad de las respuestas.  
**Obtienes:** evals/golden.yaml y evals/historial.md

> Solo si tu producto lleva IA dentro; si no, sáltalo.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/06-ia.md, prompts/system.md y evals/casos-dificiles.md. Monta el
sistema de evaluación de la parte de IA. Explícamelo asumiendo que nunca
he hecho esto, e instálalo y déjalo funcionando.

1. GOLDEN DATASET — escribe evals/golden.yaml (o el formato de la
   herramienta) con 25 casos representativos y su respuesta correcta o los
   criterios que debe cumplir. Incluye casos fáciles, casos límite y casos
   que deberían ser rechazados.
2. MÉTRICAS — POCAS métricas de alta señal: demasiadas hacen el sistema
   ruidoso, caro y difícil de interpretar. Si hay RAG, incluye fidelidad
   al contexto, relevancia de la respuesta y calidad de la recuperación.
3. HERRAMIENTA — recomienda una (Promptfoo, DeepEval o Ragas según el
   caso), instálala y escribe la configuración.
4. EJECÚTALA y enséñame el resultado interpretado.
5. UMBRALES iniciales de aprobado. Avísame de que tendré que recalibrarlos
   tras unas semanas con datos reales, porque los casos reales nunca se
   distribuyen como el dataset de prueba.
6. HISTORIAL — crea evals/historial.md y anota ahí esta primera
   ejecución. Es una tabla con una fila por cada vez que se relanzan los
   evals: fecha · qué cambió (prompt, modelo, datos o umbrales) ·
   resultado de cada métrica · decisión tomada. En un producto de IA, el
   cambio que rompe la calidad casi nunca es de código, y eso es justo lo
   que el historial de git no explica: sin esta tabla, cuando la calidad
   baje no habrá forma de saber desde cuándo ni por culpa de qué. Es
   además de donde saldrán las cifras reales de los Pasos 19 y 20, que
   tienen prohibido inventarlas.
7. Añade a AGENTS.md una nota: relanzar los evals siempre que cambie el
   prompt, el modelo o los datos, y añadir una fila a evals/historial.md
   cada vez.
````

[← Anterior](13-pruebas.md) · [Índice](../README.md) · [Siguiente →](15-barreras-de-seguridad.md)
