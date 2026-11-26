# Paso 19 · Contar el proyecto

**Para qué:** Explicarlo a otras personas (portfolio o cliente).  
**Obtienes:** docs/case-study.md

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/00-problema.md, docs/01-historias.md, docs/02-mvp.md,
docs/03-legal.md, docs/04-spec.md, docs/05-plan-tecnico.md, docs/06-ia.md,
docs/07-tareas.md, docs/08-emergencia.md, docs/09-rutina.md,
docs/bitacora.md, docs/prueba-usuarios.md y evals/historial.md. Si alguno
no existe, sigue sin él y dilo al final.

Escribe docs/case-study.md. Esto mira hacia FUERA: lo va a leer alguien que
no conoce el proyecto y que decide en dos minutos si le interesa. Nada de
jerga sin explicar, nada de enumerar tecnologías por lucirlas.

Estructura:

1. EN UNA FRASE — qué es y para quién.
2. EL PROBLEMA — a quién le dolía qué, antes de que esto existiera. Con la
   escena concreta de docs/00-problema.md, no en abstracto.
3. EL USUARIO — la persona real a la que va dirigido.
4. QUÉ SE CONSTRUYÓ — el recorrido crítico del MVP, contado como lo vive el
   usuario en pantalla.
5. DECISIONES CLAVE — las tres o cuatro que de verdad marcaron el proyecto.
   Para cada una: qué se eligió, qué se descartó y por qué. Sácalas de
   docs/bitacora.md, que es donde está el porqué real.
6. ARQUITECTURA — cómo encajan las piezas, en un párrafo que se entienda
   sin ser técnico, más un diagrama de texto simple si ayuda.
7. EL PAPEL DE LA IA — qué hace la IA, qué se resolvió con código normal, y
   en qué peldaño de la escalera de complejidad se quedó y por qué no se
   subió más. Que se note que la contención fue deliberada.
8. SEGURIDAD Y CUMPLIMIENTO — los guardrails, lo que encontró el red team y
   se corrigió, y la clasificación de docs/03-legal.md.
9. RESULTADOS — las métricas reales que salen de la vigilancia del Paso 18
   y de evals/historial.md: coste por interacción, tiempo de respuesta,
   tasa de éxito, resultados de los evals. Si hubo prueba con usuarios,
   añade qué se cambió por lo que se vio allí: es de lo que más dice de
   alguien que construye.
10. QUÉ APRENDÍ Y QUÉ HARÍA DISTINTO — honesto, incluidos los errores.

REGLA DURA: prohibido inventar cifras. Si una métrica todavía no se ha
medido, escribe "pendiente de medición" y sigue. Un case study con números
inventados es humo, se detecta enseguida y quema la credibilidad de todo lo
demás. Lo mismo con los plazos y con el número de usuarios.

SEGUNDA REGLA: nada de superlativos ni lenguaje de folleto. "Reduce el
tiempo de X de 20 a 4 minutos" vale; "solución revolucionaria impulsada por
IA de última generación" no vale.

Al terminar, dime qué secciones han quedado flojas por falta de datos y qué
necesitaría medir para completarlas. Haz commit.
````

[← Anterior](18-vigilar.md) · [Índice](../README.md) · [Siguiente →](20-memoria.md)
