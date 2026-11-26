# Paso 15 · Barreras de seguridad

**Para qué:** Limitar lo que puede salir mal.  
**Obtienes:** protecciones programadas y probadas

> Solo si tu producto lleva IA dentro; si no, sáltalo.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/04-spec.md y docs/06-ia.md. Diseña e implementa las barreras de
seguridad (guardrails) del sistema, en capas. Para cada capa dime qué la
dispara, qué pasa cuando salta y qué ve el usuario:

1. Clasificador de relevancia — bloquea lo que se sale del ámbito.
2. Clasificador de seguridad — detecta intentos de manipular las
   instrucciones.
3. Filtro de datos personales — revisa la salida antes de mostrarla.
4. Moderación de contenido.
5. Salvaguardas por herramienta según el riesgo del Paso 12: qué acciones
   exigen confirmación explícita y cuáles aprobación humana.
6. Reglas deterministas simples — límites de longitud, listas de bloqueo,
   filtros de patrones.
7. Validación de la salida — formato y tono.

Además:
- Implementa los dos disparadores de INTERVENCIÓN HUMANA: superar un
  umbral de fallos, y cualquier acción sensible o irreversible.
- Ordena por prioridad, empezando por privacidad de datos y seguridad de
  contenido.
- Avísame de cualquier barrera que pueda molestar a usuarios legítimos y
  cómo equilibrarlo.
- LÍMITES DE USO (rate limiting): máximo de peticiones por usuario y por IP
  en un tiempo dado, y tope diario de gasto de IA por usuario, con un
  mensaje claro al superarlos.
- TOKENS Y CONTEXTO: tamaño máximo de entrada y qué pasa cuando una
  conversación desborda la ventana de contexto (resumir, recortar o avisar),
  sin romperse en silencio.
- FALLBACK: si la API del modelo falla, tarda o se queda sin cupo, reintento
  limitado, alternativa o mensaje honesto, y el resto de la app sigue
  funcionando.
- Escribe pruebas que verifiquen que cada barrera funciona, y ejecútalas.
````

[← Anterior](14-evaluar-la-ia.md) · [Índice](../README.md) · [Siguiente →](16-atacar-tu-app.md)
