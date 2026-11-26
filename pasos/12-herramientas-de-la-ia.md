# Paso 12 · Herramientas de la IA

**Para qué:** Dar a la IA acciones difíciles de usar mal.  
**Obtienes:** las herramientas programadas

> Solo si tu producto lleva IA dentro; si no, sáltalo.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/06-ia.md y docs/04-spec.md. Diseña e implementa las herramientas
que el agente de mi app va a poder usar. Para cada una, documenta en el
propio código:

1. NOMBRE — descriptivo e inconfundible respecto a las demás.
2. DESCRIPCIÓN — como se la explicarías a alguien nuevo en el equipo: qué
   hace, cuándo usarla y cuándo NO usarla.
3. PARÁMETROS — nombres sin ambigüedad posible ("user_id", nunca "user"),
   con tipo y si es obligatorio.
4. EJEMPLO de uso correcto y ejemplo de uso incorrecto frecuente.
5. QUÉ DEVUELVE, incluido cuando no encuentra nada o falla.
6. DISEÑO A PRUEBA DE ERRORES — cómo has diseñado los parámetros para que
   sea difícil equivocarse. Si detectas una forma en que el modelo podría
   usarla mal, REDISEÑA la herramienta en vez de añadir advertencias al
   prompt.
7. NIVEL DE RIESGO (bajo/medio/alto).

Limita el tamaño de lo que devuelve cada herramienta: una respuesta enorme
llena el contexto y degrada al modelo. Propón paginación, filtros o
truncado donde haga falta.

Al terminar, recuérdame usar el prompt de bitácora (pasos/bitacora.md): qué herramientas se descartaron
y por qué es justo lo que no queda escrito en ningún sitio.
````

[← Anterior](11-instrucciones-de-la-ia.md) · [Índice](../README.md) · [Siguiente →](13-pruebas.md)
