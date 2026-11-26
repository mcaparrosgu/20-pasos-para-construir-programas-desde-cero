# Paso 7 · El papel de la IA

**Para qué:** Decidir dónde hace falta IA y dónde no.  
**Obtienes:** docs/06-ia.md

> Si decides que no hace falta IA, salta los pasos 11, 12, 14 y 15.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/04-spec.md. Actúa como ingeniero de IA senior. Tu sesgo debe ser
hacia la solución MÁS SIMPLE posible, no hacia la más impresionante.

Escribe docs/06-ia.md con:

1. QUÉ NO NECESITA IA — partes que se resuelven mejor con código
   determinista de toda la vida. Sé generoso con esta lista.
2. QUÉ SÍ NECESITA IA — solo lo que requiere criterio, lenguaje natural o
   datos no estructurados. Para cada parte, en qué peldaño está y por qué:
   1: una llamada al modelo con buenas instrucciones
   2: lo anterior + acceso a mis documentos (RAG)
   3: workflow de pasos fijos encadenados
   4: agente que decide sus propios pasos
3. JUSTIFICACIÓN de cada peldaño superior al 1: qué se rompe exactamente
   si me quedo en el anterior.
4. HERRAMIENTAS que necesita la IA. Para cada una: qué hace, si solo lee o
   escribe, si es reversible, y riesgo BAJO/MEDIO/ALTO.
5. COSTE por interacción y al mes con el volumen previsto.
6. QUÉ PASA CUANDO SE EQUIVOCA en cada punto: consecuencia real y cómo lo
   detectaríamos.
7. QUÉ PASA SI EL MODELO NO RESPONDE — caída del proveedor, límite de uso
   alcanzado, respuesta lentísima: alternativa (otro modelo, respuesta de
   reserva o mensaje honesto) y qué sigue funcionando sin IA.
8. LÍMITES DE TOKENS Y CONTEXTO — tamaño máximo de la entrada y de la
   conversación, y qué se hace al superarlo (resumir lo antiguo, recortar o
   avisar).
````

[← Anterior](06-tecnologia.md) · [Índice](../README.md) · [Siguiente →](08-tareas.md)
