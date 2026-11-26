# Paso 20 · Aprender del proyecto

**Para qué:** Entender cada decisión para la próxima vez.  
**Obtienes:** docs/memoria.md

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Adopta el tono de quien enseña a alguien que empieza de cero: cada término técnico con definición breve, analogía cotidiana y
ejemplo real, y el porqué siempre antes del qué.

Esto mira hacia DENTRO. El case study del Paso 19 es para que otros
entiendan el producto; esta memoria es para que yo entienda las decisiones.
Son documentos distintos: no repitas aquí el case study.

FUENTES PERMITIDAS, y solo estas: docs/bitacora.md, docs/glosario.md, los
documentos docs/00 a docs/09, docs/prueba-usuarios.md, prompts/system.md,
seguridad/red-team.md, evals/historial.md y el historial de git (léelo con
git log).

REGLA ANTI-INVENCIÓN, LA MÁS IMPORTANTE DE ESTE PASO: si el porqué de una
decisión no consta en ninguna de esas fuentes, escribe "no registrado" y
sigue. NO lo reconstruyas, no lo deduzcas, no lo redactes de forma
plausible. Una memoria que explica razonamientos que nunca ocurrieron me
enseña cosas falsas, y como suena bien no me daría cuenta. Los huecos son
información útil: enseñan a usar mejor la bitácora la próxima vez.

Escribe docs/memoria.md:

1. CÓMO LEER ESTE DOCUMENTO — dos líneas.
2. EL PROYECTO EN UNA PÁGINA — de qué iba y en qué acabó.
3. RECORRIDO POR FASES (A a F). Para cada decisión importante:
   - Qué se decidió.
   - Qué alternativas había.
   - Por qué se eligió esa (de la bitácora; si no consta, "no registrado").
   - Qué habría pasado si se elige la otra.
   - QUÉ HAY QUE ENTENDER PARA QUE ESTO TENGA SENTIDO — el concepto técnico
     detrás, explicado con el tono de enseñanza descrito arriba. Este apartado
     es el corazón del documento.
4. LOS MOMENTOS EN QUE ME PERDÍ — recoge lo que quedó marcado como "no
   entendido" en la bitácora y explícalo ahora con calma, uno por uno.
5. LOS CINCO ERRORES QUE CASI COMETO — decisiones que estuvieron a punto de
   tomarse mal, qué las evitó, y cómo reconocer ese mismo error en el
   próximo proyecto.
6. GLOSARIO DEL PROYECTO — parte de docs/glosario.md, que se ha ido
   escribiendo sobre la marcha con la bitácora, y respeta lo que ya está
   ahí: esas definiciones se escribieron el día que el término costó
   entenderlo, y valen más que cualquier reformulación tuya de hoy.
   Complétalo con los términos que aparecieron y no llegaron a anotarse,
   cada uno con definición de una línea, analogía y dónde se usó dentro de
   este proyecto. Ordenado alfabéticamente.
7. QUÉ ME LLEVO PARA EL PRÓXIMO PROYECTO — lo que repetiría y lo que
   cambiaría del propio método.

Extensión: lo que haga falta, pero sin relleno. Frases cortas. Si una
sección no tiene material real detrás, dilo en vez de estirarla.

Al terminar, dime cuántos "no registrado" han salido y en qué fases se
concentran. Ese número mide lo bien que se usó la bitácora. Haz commit.
````

[← Anterior](19-case-study.md) · [Índice](../README.md)
